# Armazenamento e ciclo de vida de plugins

--8<-- "docs/pt/plugins/development/.version.md"

Implemente `stop(context)` para liberar recursos quando o plugin for desativado, excluído ou recarregado. Se `stop()` não estiver presente, o Dispatcharr chama `run("stop", {}, context)` como fallback de compatibilidade.

Ao desativar e excluir, `stop()` é executado dentro de uma transação de banco de dados enquanto o registro do plugin está bloqueado (locked). Mantenha-o curto e não feche conexões de banco de dados dentro desse hook. Se ocorrer um erro de banco de dados, suas alterações no banco são revertidas e a desativação ou exclusão ainda é concluída.

Use `context["code_dir"]` para arquivos empacotados com o plugin. Trate esse diretório como somente leitura. Use `context["data_dir"]` para estado mutável persistente, como um banco de dados local, cache ou dados baixados. O Dispatcharr armazena esses dados persistentes em `/data/plugins/_data/<canonical-plugin-id>/`, de modo que sobrevivem a atualizações de plugins gerenciados que substituem o diretório versionado de código.

Plugins gerenciados usam seu slug do repositório como identidade de dados. Se um repositório remover um plugin ou se uma importação via ZIP substituir um plugin gerenciado, o Dispatcharr preserva essa identidade quando o plugin passa a ser não gerenciado. O Dispatcharr reserva `_uploads` dentro de `data_dir` para [uploads de campos de arquivo](settings-fields.md).

!!! info "Arquivos e dados do plugin"
    O Dispatcharr cria `data_dir` quando monta um contexto de ação ou de liderança, não durante a descoberta ou importação. Trata-se de um diretório estável `_data/<canonical-plugin-id>/` para o estado mutável daquele plugin. Não assuma que ele exista no momento da importação do módulo nem em `Plugin.__init__`. O Dispatcharr não fornece um diretório genérico de arquivos estáticos nem rotas HTTP de plugins. Leia arquivos empacotados a partir de `code_dir`; use um `logo.png` na raiz apenas para o ícone do plugin.

??? example "Armazenar estado persistente do plugin"
    ```python
    from pathlib import Path

    cache_file = Path(context["data_dir"]) / "cache.json"
    cache_file.write_text('{"last_sync": "2026-10-22"}')
    ```

Gravar fora dos diretórios de código e de dados exige a capacidade apropriada. Consulte [Manifesto e capacidades de plugins](capabilities-and-security.md).

## Diretórios monitorados

O contexto `dispatcharr` está disponível em `get_fields`, ações, `stop` e hooks de liderança. Seu mapeamento `directories` expõe os caminhos monitorados `logos` (`/data/logos`), `m3u` (`/data/m3us`) e `epg` (`/data/epgs`). Os caminhos podem não existir até serem necessários.

```python
from pathlib import Path

api = context["dispatcharr"]
logos_dir = Path(api["ensure_directory"]("logos"))
snapshot = logos_dir / "my-plugin-snapshot"
# Remova um diretório apenas após verificar que seu conteúdo pertence ao seu plugin.
if snapshot.is_dir():
    api["remove_directory"](snapshot)
```

`ensure_directory(name)` cria sob demanda um diretório monitorado nomeado e retorna seu caminho. `remove_directory(path)` remove uma árvore de diretórios usando um caminho absoluto abaixo do diretório de dados do plugin ou de um diretório monitorado. Ele rejeita os diretórios raiz em si, caminhos fora deles e travessia por links simbólicos (symlinks). Um destino inexistente lança `FileNotFoundError`. Os plugins devem verificar se o conteúdo compartilhado pertence a eles antes de removê-lo.

Para `manifest_version` 2 ou superior, criar um diretório monitorado ou remover uma árvore abaixo dele exige `filesystem_write`; remover uma árvore abaixo do próprio diretório de dados do plugin não exige. As versões 0 e 1 não aplicam essa verificação de capacidade. Os auxiliares de descoberta expiram quando `get_fields` retorna. Os auxiliares de tempo de execução param de funcionar quando a instância carregada do plugin é substituída ou removida. Essas verificações não são uma sandbox nem um limite de isolamento.
