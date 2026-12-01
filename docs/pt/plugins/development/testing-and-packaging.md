# Testar e empacotar um plugin

--8<-- "docs/pt/plugins/development/.version.md"

Desenvolva e teste o plugin em seu próprio repositório ou espaço de trabalho local. O registro oficial de plugins do Dispatcharr distribui versões revisadas; ele não é um ambiente de desenvolvimento de plugins nem substitui o fluxo de testes do autor.

## Testar localmente

Coloque o diretório do plugin em `data/plugins/` em uma instalação padrão com Docker Compose e recarregue os plugins pela interface do Dispatcharr após alterar os arquivos. O Dispatcharr não monitora o sistema de arquivos nem recarrega o código automaticamente.

Use este checklist antes de empacotar:

1. Recarregue o plugin e confirme se nome, versão, descrição, campos e ações aparecem como esperado.
2. Ative o plugin e aprove cada capacidade solicitada.
3. Salve cada tipo de campo de configuração usado pelo plugin, incluindo valores inválidos quando aplicável.
4. Execute cada ação manual e confirme se os erros são úteis para um administrador.
5. Dispare cada evento assinado e confirme se campos opcionais ausentes no payload são tratados com segurança.
6. Teste o comportamento ao desativar, recarregar e excluir. Confirme se `stop()` libera recursos.
7. Para tarefas em segundo plano, inspecione o progresso e o histórico de tarefas. Para serviços persistentes, teste a reinicialização de workers e a transferência de liderança.
8. Reinicie o Dispatcharr e confirme se os dados persistentes são lidos de `context["data_dir"]`.
9. Se o plugin usa campos de arquivo (`file`), teste a persistência de uploads entre atualizações e a escolha de dados na desinstalação. Verifique se envios mais antigos armazenados no diretório de código do plugin precisam ser enviados novamente.
10. Se o plugin usa gerenciadores de contexto de socket, teste a limpeza em saídas normais e com exceções e verifique se as operações de rede exigem as capacidades apropriadas.

A suíte `python manage.py test` do próprio Dispatcharr valida o Dispatcharr. Os autores de plugins devem manter testes adequados ao seu próprio código e dependências.

## Preparar um arquivo compactado importável

Um arquivo compactado de plugin precisa conter código Python que o Dispatcharr possa carregar:

- um `plugin.py` que exporte `Plugin`, ou
- um `__init__.py` de pacote que exporte `Plugin`.

Inclua `plugin.json` para que o Dispatcharr possa inspecionar metadados e interface antes de ativar o plugin. Inclua um `logo.png` quando o plugin precisar de uma imagem personalizada na interface.

Use um nome claro para o diretório do plugin e teste o ZIP final em **My Plugins** antes de distribuí-lo. O Dispatcharr aceita arquivos com os arquivos do plugin na raiz do ZIP ou dentro de diretórios, mas os autores devem usar um layout simples e previsível. Não dependa do comportamento de descoberta de arquivos compactados para escolher entre múltiplos pontos de entrada possíveis.

Uma importação direta por ZIP não valida todos os campos do manifesto nem aplica metadados de compatibilidade. Teste exatamente o arquivo compactado que os usuários vão instalar.

??? warning "Não dependa da descoberta de arquivos compactados"
    O Dispatcharr consegue encontrar um ponto de entrada de plugin na raiz do ZIP ou dentro de diretórios. Empacote um único ponto de entrada claro (`plugin.py` ou `__init__.py` do pacote) para que o código selecionado seja previsível.

## Compatibilidade e lançamentos

Ao publicar por meio de um repositório, use `min_dispatcharr_version` e `max_dispatcharr_version` para descrever as versões do Dispatcharr suportadas por um lançamento. O Plugin Hub usa esses metadados ao avaliar uma instalação ou atualização.

Os metadados de compatibilidade não são aplicados em importações diretas por ZIP. Ainda assim, é útil documentar as versões suportadas no README e nas notas de lançamento do plugin.

Use um esquema de versionamento de plugin que permita aos usuários e mantenedores identificar atualizações. O registro oficial aceita versões SemVer estáveis como `1.2.3` e versões de pré-lançamento (prerelease) como `1.2.3-rc.1`. Um pré-lançamento precisa ser baseado em uma versão estável anterior com a mesma versão base.

## Antes de publicar

Antes de enviar um plugin para um registro:

- teste o arquivo empacotado em uma instalação limpa;
- revise as capacidades e remova solicitações desnecessárias;
- forneça um README com orientações de instalação, configuração e solução de problemas;
- forneça uma licença e informações de manutenção;
- documente serviços externos, credenciais, portas e dependências;
- confirme se o plugin lida com segurança com atualização, desativação e recarregamento.

Para o processo oficial de envio, consulte [Publicar no registro oficial de plugins](publishing.md).
