# Publicar no registro oficial de plugins

--8<-- "docs/pt/plugins/development/.version.md"

O repositório oficial [Dispatcharr Plugins](https://github.com/Dispatcharr/Plugins) é um registro de distribuição. Desenvolva, teste e mantenha seu plugin em seu próprio repositório ou espaço de trabalho antes de enviá-lo.

Antes de enviar, confirme se o plugin empacotado funciona no Dispatcharr, solicita apenas as capacidades de que precisa, inclui metadados e documentação úteis e possui uma licença suportada.

!!! info
    O registro oficial distribui versões revisadas. Ele não substitui o repositório de código-fonte, a suíte de testes nem o processo de lançamento do seu plugin.

## Escolha um modelo de contribuição

O registro oficial aceita dois modelos de contribuição:

- **Plugin externo:** mantenha o plugin em seu próprio repositório público e forneça um lançamento ZIP versionado via HTTPS. O registro cataloga, verifica, republica e publica os metadados desse lançamento.
- **Plugin padrão:** envie o código-fonte do plugin no diretório `plugins/<slug>/` do registro. O registro empacota o código-fonte para distribuição.

Escolha o modelo que melhor se adapta ao processo de manutenção e lançamento do seu plugin. O guia de contribuição do registro define os requisitos atuais de metadados, versionamento, validação e lançamento.

## Publicar um pré-lançamento (prerelease)

Use um sufixo SemVer de pré-lançamento como `1.2.3-rc.1` ao publicar um release candidate. O registro mantém os metadados estáveis `latest` apontando para a versão estável e retém um candidato a pré-lançamento por plugin. Um pré-lançamento exige uma versão estável anterior com a mesma versão base.

Consulte o guia de contribuição para conhecer as regras atuais de validação e substituição de pré-lançamentos.

## Enviar seu plugin

Siga o [guia oficial de contribuição de Plugins](https://github.com/Dispatcharr/Plugins/blob/main/CONTRIBUTING.md) para o processo completo de envio.

Ele é a fonte de verdade para:

- metadados obrigatórios de catálogo e licenciamento;
- regras de nomenclatura e versionamento de plugins;
- requisitos para arquivos de lançamento externos;
- metadados de compatibilidade;
- validação e revisão de pull requests;
- artefatos de lançamento gerados, checksums e assinaturas.

Os colaboradores também devem seguir o [Código de Conduta](https://github.com/Dispatcharr/Plugins/blob/main/CODE_OF_CONDUCT.md) do repositório.

## Documentação relacionada

- [Testar e empacotar um plugin](testing-and-packaging.md)
- [Manifesto e capacidades de plugins](capabilities-and-security.md)
