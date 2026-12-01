# Migrar um plugin existente

--8<-- "docs/pt/plugins/development/.version.md"

Plugins sem `manifest_version` usam a versão 0. As versões 1 e 2 do manifesto exigem o Dispatcharr 0.34.0 ou superior. Consulte [Manifesto e capacidades de plugins](capabilities-and-security.md) para a referência de versões e capacidades.

Antes de alterar o manifesto, teste uma cópia do plugin em uma instância compatível do Dispatcharr. Registre as configurações existentes e faça backup dos arquivos mutáveis para poder verificar se a atualização preserva os dados de que os usuários precisam.

## Migrar da versão 0 para a 1

Adicione `manifest_version: 1` em `plugin.json` e declare as capacidades de que o plugin precisa. Os administradores precisarão aprovar as capacidades solicitadas antes de ativá-lo. A versão 1 também oferece suporte a tipos de campos de configuração e atributos mais recentes; consulte [Campos de configuração de plugins](settings-fields.md).

Por exemplo, um plugin que chama uma API externa pode começar com:

```json
{
  "manifest_version": 1,
  "capabilities": ["outbound_network"]
}
```

Adicione essas chaves ao manifesto existente em vez de substituir o nome, os campos e as ações. Inclua todas as capacidades de que o plugin precisa, recarregue-o e verifique o aviso de aprovação e as configurações antes de continuar.

## Preparar para a versão 2

1. Mova o estado mutável do diretório substituível de código do plugin para `context["data_dir"]`. Consulte [Armazenamento e ciclo de vida de plugins](storage-and-lifecycle.md).
2. Substitua tarefas persistentes iniciadas durante a importação ou em `Plugin.__init__` por serviços gerenciados de líder. Declare `persistent_service` e quaisquer outras capacidades necessárias para o serviço.
3. Use `dispatch_task` para ações do plugin e `dispatch_internal_task` apenas para tarefas oficiais aprovadas. Declare as capacidades correspondentes.
4. Revise todo acesso a rede, subprocessos e sistema de arquivos. Declare as capacidades apropriadas; depois, defina `manifest_version` como 2 e teste apenas com essas declarações.
5. Teste ativação, atualizações, ações, recarregamento, desativação e transferência de liderança de serviços. Uma atualização que solicite novas capacidades exige aprovação do administrador.

Por exemplo, uma ação que antes gravava `cache.json` ao lado de `plugin.py` pode passar a usar o caminho persistente fornecido pelo Dispatcharr:

```python
from pathlib import Path

def run(self, action, params, context):
    cache_file = Path(context["data_dir"]) / "cache.json"
    cache_file.write_text("{}", encoding="utf-8")
    return {"status": "ok"}
```

Planeje como os dados existentes serão copiados para o novo local antes de publicar a atualização. Teste uma atualização com dados reais existentes; depois, recarregue e reinicie para confirmar que o plugin lê os dados a partir do diretório persistente. Por fim, altere o manifesto para a versão 2 e repita os testes de ações e de ciclo de vida.

As verificações da versão 2 são salvaguardas de melhor esforço, não uma sandbox. Os plugins continuam executando código Python confiável dentro do Dispatcharr.
