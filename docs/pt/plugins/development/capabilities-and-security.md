# Manifesto e capacidades de plugins

--8<-- "docs/pt/plugins/development/.version.md"

O arquivo `plugin.json` descreve um plugin sem importar seu código Python. O Dispatcharr o utiliza para exibir metadados, configurações, ações e solicitações de capacidades enquanto o plugin está desativado. Para plugins ativados, campos não vazios fornecidos pela classe `Plugin` têm precedência sobre os campos do manifesto.

## Estrutura do manifesto

Um manifesto é um objeto JSON. Novos plugins devem declarar `manifest_version: 1` ou superior.

```json
{
  "manifest_version": 2,
  "name": "Example Plugin",
  "version": "1.0.0",
  "description": "An example Dispatcharr plugin",
  "author": "Example Author",
  "help_url": "[https://example.com/example-plugin](https://example.com/example-plugin)",
  "capabilities": [],
  "fields": [],
  "actions": []
}
```

| Chave | Finalidade |
| --- | --- |
| `manifest_version` | Seleciona o modelo de capacidades. |
| `name` | Nome de exibição. |
| `version` | Versão do plugin. |
| `description` | Descrição curta. |
| `author` | Nome de exibição do autor. |
| `help_url` | Link para a ajuda do plugin. |
| `capabilities` | Solicitações de capacidades para `manifest_version` 1 ou superior. |
| `fields` | Definições da interface de configurações. |
| `actions` | Ações que usuários ou eventos podem executar. |

Outras chaves de nível superior são ignoradas pelo Dispatcharr. `fields`, `actions` e `capabilities` devem ser listas JSON. Entradas inválidas nas listas são descartadas. Se `plugin.json` estiver ausente, ilegível, malformado ou se seu valor raiz não for um objeto, o Dispatcharr trata o plugin como legado. Um manifesto válido que omite `manifest_version` é um manifesto versão 0, não um plugin legado.

## Versões de manifesto

As capacidades (capabilities) declaram o acesso de que um plugin precisa. O Dispatcharr exibe novas capacidades solicitadas antes que o usuário ative um plugin ou aceite uma atualização de plugin gerenciado.

Adicione capacidades a um manifesto versão 1 ou superior:

```json
{
  "manifest_version": 2,
  "capabilities": [
    "outbound_network",
    "filesystem_write"
  ]
}
```

Declare apenas as capacidades de que o seu plugin precisa. Uma capacidade funciona como uma divulgação ao administrador e, para `manifest_version` 2 ou superior, ativa as verificações suportadas em tempo de execução.

## Aprovação de capacidades

Antes que um plugin com novas capacidades efetivas possa ser ativado, um administrador precisa reconhecê-las e aprová-las na interface do Dispatcharr. Uma atualização de plugin gerenciado que adicione capacidades exige uma nova aprovação.

A aprovação é uma etapa administrativa. Ela não equivale à aplicação em tempo de execução. As verificações em tempo de execução do `manifest_version` 2 ou superior usam as capacidades declaradas pelo plugin, e não o registro de aprovação.

Uma ação declarada com `"async": true` solicita automaticamente `background_tasks`, mesmo quando essa capacidade não está listada explicitamente.

## Capacidades disponíveis

| Capacidade | Introduzida | Removida | Declare quando o plugin precisar | Exemplo |
| --- | --- | --- | --- | --- |
| `background_tasks` | v1 |  | Enfileirar tarefas do plugin para execução posterior. | Iniciar uma varredura longa após responder ao usuário.<br>`context["dispatch_task"]("scan", {})` |
| `persistent_service` | v1 |  | Executar um serviço persistente com eleição de líder. | Iniciar um serviço gerenciado pelo host para o líder eleito.<br>`context["start_service"](self._run_service)` |
| `network_listener` | v1 |  | Vincular (bind) ou escutar em um socket de rede. | Receber requisições de webhook em uma porta local.<br>`socket.bind(("0.0.0.0", 9000))` |
| `subprocess` | v1 |  | Iniciar um subprocesso. | Executar uma ferramenta de linha de comando incluída.<br>`subprocess.run(["tool", "--sync"])` |
| `outbound_network` | v1 |  | Fazer conexões de rede de saída. | Chamar a API de um serviço externo.<br>`requests.get("https://api.example.com")` |
| `filesystem_write` | v1 |  | Gravar fora dos diretórios de código e dados do plugin. | Exportar um relatório para outro diretório montado.<br>`open("/exports/report.txt", "w")` |
| `celery_dispatch` | v1 |  | Despachar uma tarefa Celery interna aprovada do Dispatcharr. | Atualizar uma conta M3U por meio de uma tarefa permitida.<br>`context["dispatch_internal_task"]("apps.m3u.tasks.refresh_single_m3u_account", [account_id])` |
| `proxy_internals` | v1 |  | Declarar intenção de uso de recursos internos do proxy. | Nenhuma API estável de plugin está disponível atualmente.<br>`# Do not rely on an internal import` |
| `user_data` | v1 |  | Declarar intenção de acesso a dados relacionados a usuários. | Nenhuma API estável de plugin está disponível atualmente.<br>`# Do not rely on this as an access grant` |
| `external_dependencies` | v1 |  | Declarar dependência de software ou serviço externo. | Verificar se uma ferramenta necessária está presente.<br>`shutil.which("ffmpeg")` |

Nomes de capacidades desconhecidos são preservados e exibidos aos administradores como capacidades personalizadas. Use uma capacidade conhecida sempre que ela descrever com precisão o acesso necessário.

Capacidades removidas aparecerão com o nome riscado e exibirão sua versão de remoção nesta tabela.

!!! info "Capacidades apenas de metadados"
    `proxy_internals`, `user_data` e `external_dependencies` são registradas para aprovação do administrador e metadados de compatibilidade. Elas não expõem atualmente uma API estável de plugin nem instalam dependências.

| Versão do manifesto | Versão mínima do Dispatcharr | Versão máxima do Dispatcharr | Declarações de capacidades | Aprovação do administrador | Verificações em tempo de execução |
| --- | --- | --- | :---: | :---: | :---: |
| v0 | Não definida | Não definida | <i data-lucide="square-x" style="color: red; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i> |
| v1 | 0.34.0 | Não definida | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i> |
| v2 e superior | 0.34.0 | Não definida | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> |

A versão 0 inclui manifestos que omitem `manifest_version`. A versão 1 lê as declarações de capacidades e exige aprovação do administrador antes da ativação, mas não aplica verificações em tempo de execução. A versão 2 ou superior do manifesto é recomendada para novos plugins porque aplica as verificações suportadas abaixo.

## Ações

Para `manifest_version` 2 ou superior, declare toda ação executável na lista `actions` em `plugin.json`. O manifesto é autoritativo, portanto ações definidas apenas na classe Python `Plugin` não ficam disponíveis. Isso permite que o Dispatcharr determine as capacidades das ações antes de ativar o plugin. As versões 0 e 1 também suportam ações definidas em Python.

Os campos de configuração não precisam estar no manifesto: um plugin ativado pode fornecê-los pelo atributo `fields` ou por `get_fields`. Se as configurações precisarem ficar visíveis enquanto o plugin está desativado, inclua também campos adequados no manifesto. Consulte [Campos de configuração de plugins](settings-fields.md).

Cada ação precisa de um `id` e de um `label`:

```json
{
  "id": "sync",
  "label": "Synchronize",
  "description": "Fetch the latest data.",
  "confirm": {
    "title": "Synchronize now?",
    "message": "This may take several minutes."
  }
}
```

As ações também podem definir `button_label`, `button_variant`, `button_color`, `confirm`, `events` e `async`. Defina `confirm: true` para exibir uma confirmação padrão ou forneça um objeto de confirmação com `required`, `title` e `message`. Toda ação manual é executada na fila de tarefas de plugins do Dispatcharr. Uma ação com `"async": true` retorna imediatamente com um ID de tarefa e adiciona a solicitação da capacidade `background_tasks`.

As ações podem assinar eventos do Connect usando uma lista `events`. Consulte [Execução, eventos e tarefas em segundo plano](runtime-and-events.md) para detalhes sobre payloads de eventos e comportamento de execução.

??? example "Despachar uma ação de plugin"
    Declare a ação em `plugin.json` e solicite `background_tasks`; depois, enfileire-a a partir de outra ação:

    ```python
    task_id = context["dispatch_task"]("scan", {"full": True})
    return {"status": "started", "task_id": task_id}
    ```

## Verificações suportadas em tempo de execução

Para `manifest_version` 2 ou superior, o Dispatcharr aplica verificações de melhor esforço nos caminhos de código suportados:

| Capacidade | Comportamento protegido suportado |
| --- | --- |
| `background_tasks` | `context["dispatch_task"]`. |
| `persistent_service` | Hooks de líder. |
| `celery_dispatch` | `context["dispatch_internal_task"]`, além da lista de permissões (allowlist) de tarefas internas. |
| `network_listener` | Operações selecionadas de `bind` e `listen` em sockets. |
| `outbound_network` | Operações selecionadas de conexão HTTP e socket. |
| `subprocess` | Funções selecionadas do módulo `subprocess`. |
| `filesystem_write` | Gravações de arquivos fora dos diretórios de código e de dados estáveis, além de operações auxiliares do host que criam ou removem diretórios monitorados compartilhados. |

`proxy_internals`, `user_data` e `external_dependencies` são declarações informativas. Elas não adicionam proteções em tempo de execução atualmente. `external_dependencies` não instala dependências.

A capacidade `network_listener` é marcada como exigindo reinicialização na interface do usuário. Planeje plugins que escutam em portas de rede levando isso em conta.

Usar `with socket.socket() as sock:` fecha o socket ao sair do bloco, inclusive quando ocorre uma exceção. O gerenciador de contexto mantém as verificações aplicáveis de `network_listener` e `outbound_network`; ele não concede nenhuma das duas capacidades.

## Limite de segurança

Os plugins do Dispatcharr executam como código Python dentro do processo do Dispatcharr. As verificações de capacidades são uma rede de segurança de melhor esforço, não um isolamento de processos nem uma sandbox completa. Um autor de plugin confiável pode contornar verificações em nível de Python.

Instale plugins apenas de fontes em que você confia. Revise as capacidades solicitadas, a origem e a versão do plugin antes de ativá-lo. Utilize o registro oficial ou outro repositório com um processo adequado de confiança e verificação.

Para padrões de execução, consulte [Execução, eventos e tarefas em segundo plano](runtime-and-events.md).
