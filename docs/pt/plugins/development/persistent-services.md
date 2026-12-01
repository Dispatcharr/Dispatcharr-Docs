# Serviços persistentes de plugins

--8<-- "docs/pt/plugins/development/.version.md"

Não inicie um servidor persistente, listener ou loop durante a importação do módulo nem em `Plugin.__init__`. Em vez disso, use hooks de liderança e o executor de serviços gerenciado do Dispatcharr:

```python
class Plugin:
    def on_leader_acquired(self, context):
        context["start_service"](self._run_service, name="exporter")

    def _run_service(self, stop_event):
        while not stop_event.is_set():
            self._publish_metrics()
            stop_event.wait(10)

    def on_leader_lost(self, context):
        self._close_plugin_resources()
```

Declare a capacidade `persistent_service` para um plugin que implementa esses hooks. O Dispatcharr elege um worker como líder para esse plugin e gerencia a liderança por meio de um lease no Redis.

`context["start_service"](target, name=None)` inicia uma thread nativa gerenciada pelo host para o líder. A função `target` recebe um `threading.Event` chamado `stop_event`. Verifique ou aguarde esse evento regularmente e libere sockets e recursos externos prontamente quando ele for acionado.

O Dispatcharr sinaliza o `stop_event` e aguarda brevemente a thread do serviço quando a liderança é perdida, quando o plugin é desativado ou recarregado, quando a inicialização falha ou quando o worker é encerrado. `start_service` está disponível apenas em hooks de liderança. Não use `gevent.spawn`, `gevent.spawn_later` nem crie um `threading.Thread` diretamente para trabalho persistente de plugins.

O contexto de liderança fornece `settings`, `code_dir`, `data_dir`, `logger`, ações, auxiliares de despacho de tarefas e `start_service`. `settings` é um snapshot do momento da descoberta. Use `context["get_settings"]()` para ler as configurações atuais e os padrões de campos sob demanda. Ele lê o banco de dados e pode falhar se o plugin tiver sido excluído.

Um serviço líder pode enfileirar uma ação declarada como execução agendada:

```python
task_id = context["dispatch_scheduled_task"]("sync", {"full": True})
```

O despacho agendado exige `background_tasks` e verifica se o processo local ainda detém a liderança. Isso não é uma garantia de exclusividade absoluta (fencing): execuções podem se sobrepor durante mudanças de liderança, e tarefas já enfileiradas continuam após a perda de liderança.

Se um serviço encerrar inesperadamente ou lançar uma exceção, o Dispatcharr libera sua liderança e atrasa a reaquisição local com backoff. Outro worker pode assumir antes. Um administrador pode inspecionar o estado do lease e a contagem de falhas em `GET /api/plugins/plugins/<key>/service-health/`; `unknown` significa que não há registro de integridade atual disponível.

A liderança pode mudar durante reinicializações de workers ou falhas do Redis. Os hooks devem ser idempotentes, tolerar que um novo líder assuma e lidar com segurança com uma breve sobreposição entre líderes.

Se o cliente Redis estiver indisponível, o fallback pode eleger um líder em cada processo. Já uma falha de comando no Redis faz com que a aquisição ou renovação do lease falhe. Projete os serviços para tolerar líderes sobrepostos e liberar recursos externos prontamente.

Consulte [Manifesto e capacidades de plugins](capabilities-and-security.md) para os requisitos de capacidades.
