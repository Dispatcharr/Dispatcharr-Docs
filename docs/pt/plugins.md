# Plugins

Os plugins estendem o Dispatcharr com integrações e recursos opcionais. Use **My Plugins** para gerenciar plugins já instalados na sua instância ou **Find Plugins** para explorar plugins publicados por meio de repositórios configurados.

## My Plugins

Abra **My Plugins** para visualizar os plugins instalados. A partir daqui, você pode:

- importar um arquivo ZIP de plugin;
- ativar ou desativar um plugin;
- configurar as definições de um plugin e executar suas ações;
- acompanhar o progresso de tarefas em segundo plano e o histórico de execuções;
- recarregar o código de um plugin após fazer alterações locais;
- atualizar, remover ou fixar plugins instalados.

Plugins importados são armazenados em `/data/plugins`.

Use o menu de ações **…** no cartão do plugin para ativá-lo, desativá-lo, ou fixá-lo e desafixá-lo da barra lateral. Ativar um plugin pode exigir a aprovação de permissões (capabilities). Campos do tipo select e multiselect com mais de 10 opções possuem busca, incluindo células de seleção em tabelas editáveis.

Na página de detalhes de um plugin, abra **Tasks** e selecione **View history** para inspecionar execuções anteriores. Execuções concluídas com saída oferecem **Download output**, que baixa o resultado completo em JSON. O histórico está sujeito a limites de retenção.

Algumas ações de plugin atualizam configurações ou recarregam o plugin ao terminar. Edições não salvas permanecem preservadas sobre as configurações atualizadas. Se a mesma configuração mudou no servidor, sua edição não salva tem precedência até você salvar ou descartar.

Ao remover um plugin com dados salvos, o Dispatcharr pergunta se deseja manter esses dados para uma reinstalação futura ou excluí-los. Diretórios de dados salvos vazios são removidos automaticamente.

Arquivos enviados pelas configurações do plugin sobrevivem a atualizações e seguem a escolha de manter ou excluir dados ao remover um plugin. Envios mais antigos não são movidos automaticamente e podem precisar ser enviados novamente após uma atualização.

## Find Plugins

Abra **Find Plugins** para explorar plugins disponíveis nos repositórios configurados. O repositório oficial de plugins do Dispatcharr vem configurado por padrão.

Você pode pesquisar, filtrar e ordenar os plugins disponíveis e, em seguida, instalar plugins compatíveis ou atualizar plugins gerenciados já instalados. Use **Manage Repositories** para adicionar ou manter repositórios de terceiros. Atualizar um repositório verifica as versões disponíveis; recarregar plugins reinicia o código deles.

Após a instalação, você pode escolher **Enable now** quando essa opção for oferecida. Se o plugin solicitar permissões (capabilities), revise e aprove-as separadamente antes de ativá-lo. Se a ativação falhar, a caixa de diálogo de instalação permanece aberta para que você possa tentar novamente.

## Desenvolver plugins

Use a documentação de desenvolvimento de plugins para criar, testar, empacotar e publicar um plugin do Dispatcharr.

- [Início rápido de desenvolvimento de plugins](plugins/development/quick-start.md)
- [Manifesto e capacidades de plugins](plugins/development/capabilities-and-security.md)
- [Campos de configuração de plugins](plugins/development/settings-fields.md)
- [Execução, eventos e tarefas em segundo plano](plugins/development/runtime-and-events.md)
- [Armazenamento e ciclo de vida de plugins](plugins/development/storage-and-lifecycle.md)
- [Serviços persistentes de plugins](plugins/development/persistent-services.md)
- [APIs e integração](plugins/development/apis-and-integration.md)
- [Migrar um plugin existente](plugins/development/migration.md)
- [Testar e empacotar um plugin](plugins/development/testing-and-packaging.md)
- [Publicar no registro oficial de plugins](plugins/development/publishing.md)
