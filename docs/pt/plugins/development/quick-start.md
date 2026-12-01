# Início rápido de desenvolvimento de plugins

--8<-- "docs/pt/plugins/development/.version.md"

Um plugin do Dispatcharr é um diretório contendo um manifesto `plugin.json` e código Python que exporta uma classe `Plugin`. Este guia cria um plugin mínimo com uma ação e duas configurações.

Para orientações sobre manifesto, campos, ações e capacidades, consulte [Manifesto e capacidades de plugins](capabilities-and-security.md).

## Crie o diretório do plugin

Em uma instalação padrão com Docker Compose, crie um diretório no host:

```text
data/plugins/my-plugin/
```

O Dispatcharr disponibiliza esse diretório para a aplicação e para os workers Celery como:

```text
/data/plugins/my-plugin/
```

A variável `DISPATCHARR_PLUGINS_DIR` sobrescreve o diretório de plugins em tempo de execução.

## Adicione o manifesto

Crie `data/plugins/my-plugin/plugin.json`:

```json
{
  "manifest_version": 2,
  "name": "My Plugin",
  "version": "0.1.0",
  "description": "A minimal Dispatcharr plugin",
  "capabilities": [],
  "fields": [
    {
      "id": "enabled",
      "label": "Enabled",
      "type": "boolean",
      "default": true
    },
    {
      "id": "note",
      "label": "Note",
      "type": "string",
      "default": ""
    }
  ],
  "actions": [
    {
      "id": "run",
      "label": "Run"
    }
  ]
}
```

Novos plugins devem declarar `manifest_version: 1` ou superior. Recomenda-se `manifest_version` 2 ou superior porque ela ativa as verificações de capacidades em tempo de execução suportadas pelo Dispatcharr. Este exemplo não precisa de capacidades adicionais.

??? info "Por que usar um manifesto?"
    O Dispatcharr consegue ler um manifesto válido enquanto o plugin está desativado, permitindo exibir metadados, configurações, ações e solicitações de capacidades sem importar o código do plugin.

## Adicione o código do plugin

Crie `data/plugins/my-plugin/plugin.py`:

```python
class Plugin:
    def run(self, action: str, params: dict, context: dict):
        if action == "run":
            settings = context["settings"]
            return {
                "status": "ok",
                "enabled": settings.get("enabled", True),
            }

        return {
            "status": "error",
            "message": f"Unknown action: {action}",
        }
```

O Dispatcharr carrega a classe `Plugin` a partir de `plugin.py`. Um pacote pode exportar a classe em seu `__init__.py` em vez disso. Se ambos estiverem presentes, o Dispatcharr usa `plugin.py`.

Um manifesto sozinho não é suficiente para a descoberta: o diretório do plugin precisa conter `plugin.py` ou `__init__.py`.

O ID da ação passado para `run()` corresponde à ação declarada em `plugin.json`. `context["settings"]` contém os valores salvos para os campos definidos no manifesto.

Para `manifest_version` 2 ou superior, declare as ações em `plugin.json`; definições de ações apenas em Python não estão disponíveis. Os campos de configuração podem ser fornecidos em Python, embora campos no manifesto permitam ao Dispatcharr exibi-los enquanto o plugin está desativado. Consulte [Campos de configuração de plugins](settings-fields.md).

## Carregue e ative o plugin

1. Abra **Plugins** no Dispatcharr.
2. Recarregue os plugins após criar ou alterar arquivos locais. A lista de plugins usa descoberta em cache e não reescaneia automaticamente pastas copiadas ou removidas.
3. Abra **My Plugin**, revise suas configurações e ative-o.
4. Execute **Run** na página de detalhes do plugin.

Novos plugins vêm desativados por padrão. Plugins que declaram capacidades precisam ser aprovados antes de poderem ser ativados.

## Próximos passos

- Defina configurações em [Campos de configuração de plugins](settings-fields.md) e revise ações e versões de manifesto em [Manifesto e capacidades de plugins](capabilities-and-security.md).
- Saiba mais sobre eventos e tarefas de longa duração em [Execução, eventos e tarefas em segundo plano](runtime-and-events.md), e sobre dados persistentes em [Armazenamento e ciclo de vida de plugins](storage-and-lifecycle.md).
- Valide e empacote o plugin em [Testar e empacotar um plugin](testing-and-packaging.md).
