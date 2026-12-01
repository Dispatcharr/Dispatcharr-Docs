# Execução, eventos e tarefas em segundo plano

--8<-- "docs/pt/plugins/development/.version.md"

O Dispatcharr executa ações de plugins por meio da fila Celery `plugins`. Um plugin trata uma ação por meio da sua classe `Plugin`:

```python
class Plugin:
    def run(self, action: str, params: dict, context: dict):
        if action == "sync":
            return {"status": "ok"}

        return {"status": "error", "message": f"Unknown action: {action}"}
```

O valor de `action` é o ID declarado em `plugin.json`. `params` contém os valores fornecidos por quem chamou a ação. `context` fornece as configurações do plugin, o logger, o diretório de código e o diretório de dados.

## Tarefas de longa duração

Ações manuais são executadas na fila `plugins`. Uma ação normal aguarda o resultado do worker. Marque uma ação com `"async": true` quando ela deve retornar imediatamente e executar em segundo plano.

Os workers padrão consomem tanto a fila `celery` quanto a fila `plugins`. Configurações personalizadas de worker devem consumir `plugins`, caso contrário as ações de plugins permanecerão na fila. `CELERY_MIN_WORKERS` e `CELERY_MAX_WORKERS` configuram a concorrência do worker compartilhado na inicialização.

Um plugin também pode enfileirar uma de suas ações declaradas:

```python
task_id = context["dispatch_task"]("do_scan", params)
return {"status": "started", "task_id": task_id}
```

`dispatch_task` aceita apenas um ID de ação declarado no manifesto. Em um `manifest_version` 2 ou superior, exige a capacidade `background_tasks`. Uma ação marcada com `"async": true` adiciona essa solicitação de capacidade automaticamente.

Tarefas em segundo plano podem reportar progresso:

```python
context["report_progress"](50, "Scanning streams")
```

O progresso fica disponível enquanto uma tarefa ativa do plugin está em execução. O Dispatcharr registra o histórico de tarefas e envia atualizações de progresso para a interface do usuário. Reportar progresso fora de uma tarefa ativa não tem efeito.

Ações enfileiradas podem informar o resultado por meio do dicionário retornado. Retorne `{"status": "ok"}` para sucesso, `{"status": "error", "message": "..."}` para falhar a tarefa, ou `{"status": "partial", "message": "..."}` para registrar um resultado com aviso sem falhar a tarefa Celery. Os resultados de todos os desfechos, incluindo erros retornados pelo plugin, são mantidos no histórico de tarefas em segundo plano dentro dos limites de retenção. Execuções concluídas com um resultado serializável em JSON não nulo oferecem o download da saída em JSON. Uma exceção sem resultado retornado não gera arquivo de saída.

Os resultados das ações devem ser serializáveis em JSON, sem números não finitos. Um resultado inválido falha a tarefa e não é mantido. Quando uma ação aguardada retorna `status: error`, a API responde com HTTP 500 e inclui o dicionário retornado em `result`, junto com `success: false` e `error`.

O histórico de tarefas registra o gatilho como `manual`, `action`, `schedule` ou `event`; registros antigos podem ter o gatilho `unknown`. Administradores podem filtrar por gatilho quando o histórico contém mais de um gatilho distinto. Defina `PLUGIN_TASK_HISTORY_MAX_ENTRIES` para reter de 1 a 5000 registros por plugin, ou `PLUGIN_TASK_HISTORY_TTL_SECONDS` para reter registros de 1 segundo a 90 dias. Os padrões são 50 registros e 7 dias.

### Fornecer saída de diagnóstico

Para uma ação em segundo plano, retorne um dicionário serializável em JSON com detalhes que ajudem um administrador a investigar a execução. Por exemplo, uma ação de varredura pode retornar:

```python
return {
    "status": "partial",
    "message": "Some sources could not be scanned",
    "plugin_version": "1.2.3",
    "diagnostics": {
        "sources_checked": 12,
        "sources_failed": 2,
        "failure_codes": ["timeout", "invalid_response"],
    },
}
```

Use a versão real de lançamento do seu plugin em vez de um valor fixo de exemplo ao manter seu próprio plugin. Após a conclusão da ação, um administrador pode abrir **Tasks** no plugin, selecionar **View history** e usar **Download output** para salvar o resultado completo em JSON. Inclua resumos úteis e códigos de diagnóstico quando apropriado, mas não inclua senhas, tokens de API, URLs privadas, dados pessoais nem outros segredos. Revise a saída antes de compartilhá-la com o suporte. O histórico é mantido apenas dentro dos limites configurados.

### Atualizar após uma ação

Uma ação pode solicitar uma atualização no dicionário retornado:

```python
return {
    "status": "ok",
    "message": "Updated",
    "_dispatcharr": {"refresh": "plugin"},
}
```

Use `"ui"` para buscar metadados e configurações atuais do plugin sem reconstruir os valores de `get_fields` gerados na descoberta. Use `"plugin"` para recarregar o plugin no worker após o retorno da ação, reconstruir seus campos e atualizar os clientes conectados. O backend executa o recarregamento mesmo que o navegador se desconecte. Outros workers detectam o recarregamento na próxima descoberta.

As atualizações preservam edições não salvas em configurações individuais sobre os valores recém-obtidos. Se tanto o usuário quanto o servidor alteraram a mesma configuração, a edição não salva tem precedência até ser salva ou descartada.

As diretivas aplicam-se a resultados bem-sucedidos e parciais, incluindo ações em segundo plano, mas não a erros. O recarregamento de um único plugin aguarda ações ativas e outros recarregamentos explícitos nos workers que compartilham o diretório do plugin; ações apenas enfileiradas não contam como ativas. Recarregar executa os hooks de parada e afeta serviços persistentes. Se o recarregamento solicitado falhar, a tarefa reporta erro mesmo que a ação já tenha sido executada.

## Ações por evento

As ações podem assinar eventos do Connect:

```json
{
  "id": "on_channel_start",
  "label": "Handle channel start",
  "events": ["channel_start"]
}
```

Quando o Dispatcharr recebe um evento correspondente, ele enfileira a ação sem aguardar o resultado. A entrega de eventos não depende da configuração `async` da ação.

A ação recebe:

```python
params = {
    "event": event_name,
    "payload": payload,
}
```

Trate os campos do payload como específicos de cada evento. Alguns eventos incluem detalhes de stream, canal, provedor ou perfil, mas os plugins devem tolerar a ausência de campos.

## Tarefas agendadas pertencentes ao plugin

Um plugin pode importar módulos contendo tarefas Celery `@shared_task` a partir do seu ponto de entrada. Enquanto o plugin estiver ativado, o Dispatcharr registra esses nomes de tarefa como pertencentes ao plugin.

Quando o plugin é desativado, o Dispatcharr suspende suas tarefas periódicas ativadas. Quando ele é ativado novamente, o Dispatcharr restaura as tarefas que havia suspendido e que ainda existem. Excluir um plugin remove seus registros de tarefas periódicas, mas mantém intactas as definições compartilhadas de intervalo e crontab.

??? info "Propriedade de agendamentos"
    O Dispatcharr registra a propriedade de tarefas apenas para tarefas importadas enquanto o plugin está ativado. Não espere que ele gerencie agendamentos de um plugin que nunca foi carregado com sucesso.

Consulte [Armazenamento e ciclo de vida de plugins](storage-and-lifecycle.md) para dados persistentes e [Serviços persistentes de plugins](persistent-services.md) para serviços gerenciados por líder. Revise [Manifesto e capacidades de plugins](capabilities-and-security.md) antes de usar operações privilegiadas.
