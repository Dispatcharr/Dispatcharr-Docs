# Campos de configuração de plugins

--8<-- "docs/pt/plugins/development/.version.md"

Use campos de configuração para permitir que um administrador configure um plugin sem editar seu código. Adicione as definições dos campos à lista `fields` em `plugin.json` e leia seus valores em `context["settings"]` dentro de uma ação. Comece pelo [início rápido](quick-start.md) se ainda não criou um plugin.

Cada campo precisa de um `id` e de um `type`. Use `label` para campos exibidos aos usuários. Por exemplo, adicione o objeto abaixo à lista `fields` do manifesto:

Os tipos de campos e seus atributos estão sujeitos a `manifest_version`, independentemente de os campos serem definidos em `plugin.json`, no atributo `fields` da classe ou em `get_fields`. Defina `manifest_version` em `plugin.json` mesmo quando definir campos em Python. As versões abaixo são versões do manifesto, não versões de lançamento do Dispatcharr.

O Dispatcharr registra um aviso nos logs e ignora tipos de campos não suportados. Ele remove atributos não suportados, mas mantém o restante do campo. A descoberta não exclui configurações salvas. Quando pelo menos um campo possui ID, o salvamento ignora chaves desconhecidas enviadas, mas preserva valores existentes sem IDs de campo correspondentes. Quando não há IDs de campo disponíveis, o salvamento substitui as configurações salvas pelas configurações enviadas. Defina a versão correta do manifesto antes de salvar.

```json
{
  "id": "api_url",
  "label": "API URL",
  "type": "string",
  "default": "",
  "placeholder": "[https://api.example.com](https://api.example.com)",
  "help_text": "The service endpoint."
}
```

Em `run`, leia o valor salvo com `context["settings"].get("api_url", "")`. Recarregue o plugin após alterar o manifesto; em seguida, abra suas configurações, insira um valor e salve antes de executar a ação.

| Tipo | Introduzido | Removido | Uso |
| --- | --- | --- | --- |
| `string` | v0 |  | Campo de texto curto. |
| `text` | v0 |  | Campo de texto multilinha. |
| `number` | v0 |  | Campo numérico. |
| `boolean` | v0 |  | Opção ativado ou desativado. |
| `select` | v0 |  | Um valor escolhido em `options`. |
| `multiselect` | v1 |  | Múltiplos valores escolhidos em `options`. |
| `info` | v0 |  | Informação somente leitura. |
| `section` | v1 |  | Seção visual de configurações. |
| `table` | v1 |  | Lista de linhas estruturadas. |
| `file` | v1 |  | Arquivo enviado pela interface de configurações do plugin. |

Estes atributos têm requisitos adicionais de versão do manifesto:

| Atributo | Aplica-se a | Introduzido | Removido |
| --- | --- | --- | --- |
| `section` | Todos os tipos de campo | v1 |  |
| `collapsed` | `section` | v1 |  |
| `columns` | `table` | v1 |  |
| `accept`, `max_size` | `file` | v1 |  |
| `rows` | `text` | v1 |  |

Os campos também podem usar `default`, `description`, `placeholder`, `input_type`, `rows`, `min`, `max`, `step`, `value`, `options`, `section` e `collapsed` quando apropriado. `rows` define a altura inicial visível de um campo `text` e deve ser um inteiro positivo (o padrão é 4). Para `select` e `multiselect`, defina `options` úteis. O valor de uma tabela (`table`) é uma lista de objetos de linha. Defina `columns` para cada coluna da tabela usando `id`, `type` e, normalmente, `label`. As colunas de tabela suportam `string`, `number`, `boolean` e `select`. Os administradores podem redefinir as configurações do plugin para seus padrões declarados.

As opções de `select` e `multiselect` usam objetos como `{"value": "safe", "label": "Safe"}`. Um `multiselect` armazena uma lista de valores selecionados. Colunas `select` de tabelas usam o mesmo formato de opções. A ordem das linhas da tabela é preservada; valores de célula inválidos são rejeitados ao salvar as configurações, enquanto chaves armazenadas que não são mais declaradas como colunas são ignoradas em vez de excluídas.

Por exemplo, adicione este campo à lista `fields` do manifesto para permitir que um administrador escolha um modo:

```json
{
  "id": "mode",
  "label": "Mode",
  "type": "select",
  "default": "safe",
  "options": [
    {"value": "safe", "label": "Safe"},
    {"value": "fast", "label": "Fast"}
  ]
}
```

Leia o valor selecionado com `context["settings"].get("mode", "safe")`. Para seleções múltiplas, use `multiselect`, defina um padrão de lista como `[]` e declare `manifest_version` 1 ou superior.

Marcadores de seção (`section`) não armazenam valores. Um campo com um `section` que não corresponde a uma seção declarada é exibido sem agrupamento. O estado recolhido (`collapsed`) de uma seção é uma preferência de interface e não é salvo como configuração.

Campos `file` podem especificar `accept` e `max_size`. Os arquivos enviados são gravados em `_uploads/<field-id>/` dentro do `data_dir` persistente do plugin, e o Dispatcharr armazena apenas o caminho resultante na configuração. O diretório `_uploads` é reservado para arquivos gerenciados pelo Dispatcharr. O servidor restringe as extensões aceitas, limita o tamanho solicitado e impede que uploads substituam código do plugin. Valide o conteúdo enviado antes de utilizá-lo.

`accept` é uma dica para o seletor de arquivos do navegador, não um substituto para a lista de extensões permitidas no servidor. Enviar outro arquivo para o mesmo campo substitui o arquivo anterior. Os uploads sobrevivem a atualizações do plugin e seguem a escolha de manter ou excluir dados na desinstalação. Envios mais antigos armazenados no diretório de código do plugin não são movidos automaticamente e podem precisar ser enviados novamente após uma atualização.

??? example "Agrupar campos e armazenar linhas estruturadas"
    Use um campo `section` para agrupar configurações relacionadas. Um campo `table` armazena uma lista de objetos de linha cujas colunas usam os tipos `string`, `number`, `boolean` ou `select`.

    ```json
    {
      "manifest_version": 1,
      "fields": [
        {"id": "advanced", "label": "Advanced", "type": "section", "collapsed": true},
        {"id": "rules", "label": "Rules", "type": "table", "section": "advanced", "default": [], "columns": [{"id": "enabled", "label": "Enabled", "type": "boolean"}]}
      ]
    }
    ```

### Campos dinâmicos

Um plugin ativado pode definir `get_fields(self, context)` para construir seus campos de configuração durante a descoberta. Por exemplo:

```python
class Plugin:
    def get_fields(self, context):
        saved_name = context["settings"].get("name", "")
        return [{"id": "name", "label": "Name", "type": "string",
                 "default": saved_name}]
```

O contexto de descoberta contém `settings`, `data_dir`, `code_dir`, `logger` e `dispatcharr`. `settings` contém os valores salvos antes da mesclagem com os padrões dos campos, e `data_dir` pode ainda não existir. `get_fields` tem precedência sobre o atributo `fields` da classe; um resultado vazio recorre aos campos do manifesto. Os campos são reconstruídos na descoberta ou ao recarregar o plugin, não automaticamente quando um catálogo muda. Enquanto o plugin está desativado, o Dispatcharr usa os campos do manifesto sem importar seu código.

Consulte [Diretórios monitorados](storage-and-lifecycle.md#diretorios-monitorados) para conhecer os auxiliares de sistema de arquivos disponíveis durante a descoberta.
