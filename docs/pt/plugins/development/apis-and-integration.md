# APIs e integração de plugins

--8<-- "docs/pt/plugins/development/.version.md"

Os plugins executam dentro da aplicação Django do Dispatcharr. Use `context["dispatch_task"]` para ações do próprio plugin e `context["report_progress"]` para reportar progresso. Plugins podem usar models e transações do Django quando apropriado, mas não devem pedir aos usuários a URL do host ou credenciais do Dispatcharr para chamar a própria aplicação. Use `context["logger"]` para logs e evite registrar credenciais ou dados sensíveis de usuários.

Escolha a integração mais restrita adequada à tarefa:

1. Para outra ação no seu plugin, declare a ação e use `dispatch_task`. Consulte [Execução e eventos](runtime-and-events.md#tarefas-de-longa-duracao).
2. Para solicitar uma tarefa em segundo plano oficial aprovada, use `dispatch_internal_task` conforme mostrado abaixo.
3. Para acesso a dados que exija models do Django, use os models e transações da aplicação quando apropriado. Esses detalhes internos podem mudar, portanto teste nas versões do Dispatcharr suportadas pelo seu plugin.

Se HTTP for realmente necessário, use `reverse()` do Django para montar URLs internas, defina um timeout curto e declare `outbound_network` para `manifest_version` 2 ou superior.

O trabalho normal de ORM em `run()` e `stop()` é limpo automaticamente pelo Dispatcharr. Threads ou greenlets iniciados por um plugin devem fechar suas próprias conexões de banco de dados ao terminar. Mantenha tarefas pesadas fora dos hooks de ciclo de vida e use a fila em segundo plano quando apropriado.

## Tarefas internas aprovadas

`context["dispatch_internal_task"]` é limitado a tarefas do Dispatcharr explicitamente aprovadas. Declarar `celery_dispatch` é obrigatório para `manifest_version` 2 ou superior, mas não permite executar tarefas Celery arbitrárias. As tarefas aprovadas são enfileiradas em `plugins`.

Por exemplo, para enfileirar uma atualização de EPG, adicione `"celery_dispatch"` à lista `capabilities` do manifesto. Em seguida, chame o auxiliar a partir de uma ação informando o ID da fonte EPG a atualizar:

```python
task_id = context["dispatch_internal_task"](
    "apps.epg.tasks.refresh_epg_data", args=[source_id]
)
return {"status": "started", "task_id": task_id}
```

As tarefas aprovadas são `apps.epg.tasks.refresh_epg_data` e `apps.m3u.tasks.refresh_single_m3u_account`. Consulte [Execução e eventos](runtime-and-events.md) para ações pertencentes ao plugin.

Ative o plugin, aprove a solicitação de capacidade e execute a ação com um ID de fonte válido. O ID de tarefa retornado identifica o trabalho enfileirado; enfileirá-lo não significa que a atualização já foi concluída.

## Endpoints REST

Estes endpoints são úteis para integrações de interface e ferramentas externas. Eles não substituem os auxiliares em processo do plugin.

Por exemplo, após copiar o diretório de um plugin, chame o endpoint de recarregamento antes de listar os plugins. Para executar uma ação, ative o plugin primeiro e envie o ID da ação e os parâmetros para o endpoint `run`. Autentique as requisições conforme exigido pela sua instalação do Dispatcharr.

| Método e caminho | Finalidade |
| --- | --- |
| `GET /api/plugins/plugins/` | Listar plugins. |
| `POST /api/plugins/plugins/reload/` | Recarregar descoberta. |
| `POST /api/plugins/plugins/import/` | Importar um ZIP no campo multipart `file`. |
| `POST /api/plugins/plugins/<key>/settings/` | Atualizar configurações usando `{"settings": {...}}`. |
| `POST /api/plugins/plugins/<key>/run/` | Executar uma ação usando `{"action": "id", "params": {...}}`. |
| `POST /api/plugins/plugins/<key>/enabled/` | Ativar ou desativar usando `{"enabled": true}` ou `false`. |
| `DELETE /api/plugins/plugins/<key>/delete/` | Desinstalar um plugin. |

Executar uma ação de um plugin desativado retorna HTTP 403. Ao desinstalar um plugin com dados salvos não vazios, uma requisição sem escolha retorna HTTP 409 e `data_confirmation_required: true`. Repita a requisição com um corpo JSON contendo `{"data_action": "keep"}` ou `{"data_action": "delete"}`. Diretórios de dados vazios são removidos automaticamente.
