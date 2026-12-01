
[[assets/dispatcharr_ui_beta.png]](getting-started.md)

<div class="grid cards" markdown>

- :material-github: [__Repositório__ no Github](https://github.com/Dispatcharr/Dispatcharr)
- :octicons-container-16: [__Imagens__ do GH Container](https://github.com/Dispatcharr/Dispatcharr/pkgs/container/dispatcharr)
- :fontawesome-regular-circle-play: [__Como__ começar](installation.md)
- :material-cog: [__Configuração__](system.md)


</div>
## Visão Geral
O Dispatcharr (pronuncia-se como "dispatcher") é uma plataforma open-source de gerenciamento de IPTV, EPG e VOD. Ele atua como um editor de playlists (M3U/M3U8) e proxy de streams, permitindo organizar playlists complexas e servi-las para Emby, Plex, Jellyfin, ChannelsDVR ou qualquer outro cliente compatível a partir de uma única aplicação auto-hospedada.

Pense nele como o primo de IPTV da família \*arr: simples, inteligente e feito para quem busca confiabilidade e flexibilidade.

O Dispatcharr ajuda você a...

- Coletar, organizar e distribuir seus streams IPTV, com um número ilimitado de fontes M3U e EPG.
- Gerenciar dados de EPG (Guia Eletrônico de Programação), a partir de XMLTV, Schedules Direct ou guias fictícios (dummy) gerados automaticamente.
- Realizar filtragem avançada, importação de playlists e retransmissão.
- Reproduzir filmes e séries sob demanda (VOD), com metadados do IMDB/TMDB.
- Gravar TV ao vivo com um DVR integrado.
- Criar contas individuais para familiares e amigos com acesso controlado.
- Oferecer uma interface amigável para gerenciar seus streams, tudo a partir de uma única solução auto-hospedada.

## Recursos

**Streaming e proxy**

- __Motor proxy de streaming__: transmita com mais estabilidade usando menos conexões ao provedor, atendendo múltiplos clientes em um único stream de origem e com failover automático para fontes de backup quando um stream falha ou há detecção de buffering.
- __Perfis de stream (Stream profiles)__: escolha como o Dispatcharr se conecta aos streams de origem (VLC, FFmpeg, Streamlink ou um comando personalizado).
- __Perfis de saída (Output profiles)__: transcodifique o que os perfis de stream entregam antes de chegar ao cliente (por exemplo, AC3 para servidores de mídia ou AAC para navegadores), com seleção de contêiner fMP4 ou MPEG-TS.
- __Compatível com VPN__: execute o Dispatcharr atrás de um contêiner VPN como o Gluetun para que todo o tráfego dos provedores use uma única conexão VPN, permitindo que os clientes acessem conteúdo com bloqueio geográfico sem precisar de VPN própria.

**Conteúdo e dados de guia**

- __M3U e Xtream Codes__: importe, filtre e organize playlists de múltiplos provedores.
- __Correspondência e geração de EPG__: XMLTV, Schedules Direct ou guias fictícios (dummy), com auto-match para mapear os dados do guia aos seus canais.
- __Vídeo sob Demanda (VOD)__: navegue e reproduza filmes e séries com metadados completos.
- __Catch-up / timeshift__: assista novamente a programas recentes de provedores Xtream Codes que disponibilizam arquivo, com controles globais e por usuário.

**Gravação e saída**

- __DVR integrado__: agende gravações únicas ou recorrentes pelo Guia de TV, gerencie regras de séries, remova comerciais opcionalmente com Comskip e assista às gravações enquanto ainda estão em andamento.
- __Saída multiformato__: M3U, XMLTV, API Xtream Codes e emulação de dispositivo HDHomeRun.
- __Integração com servidores de mídia__: a emulação HDHomeRun permite que Plex, Emby e Jellyfin reconheçam o Dispatcharr como um sintonizador de TV ao vivo e gravem em suas próprias bibliotecas DVR. O ChannelsDVR também é suportado.

**Gerenciamento e extensibilidade**

- __Painel de estatísticas em tempo real__: monitore sessões ao vivo, de VOD e de catch-up, conexões de clientes, largura de banda, eventos de buffering e integridade dos streams.
- __Multiusuário e controle de acesso__: permissões granulares por usuário para canais, perfis e recursos, além de restrições de acesso baseadas em rede. Compartilhe streams via M3U ou API Xtream Codes.
- __Sistema de plugins__: automatize tarefas, conecte-se a serviços externos ou adicione novos fluxos de trabalho.
- __Totalmente auto-hospedado__: controle total, sem dependências de terceiros.

## Licença (GNU AGPL v3.0)

Este projeto está licenciado sob a [GNU AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.html).

* Use e Modifique - Qualquer pessoa pode usar, estudar e modificar o software.
* Compartilhe o Código-Fonte - Se você distribuir o software ou executar uma versão modificada como serviço, o código-fonte correspondente deve ser disponibilizado.
* Mantenha Aberto - Obras derivadas devem permanecer sob a mesma licença AGPL.

## Contribuições
Pull requests, relatórios de problemas e sugestões de recursos são bem-vindos! Pedimos apenas que:

Você concorde em respeitar a licença GNU AGPL v3.0.
Você siga as boas práticas e os padrões de codificação utilizados no projeto.
Você mantenha uma comunicação respeitosa com todos os colaboradores.

Suas contribuições — sejam código, documentação ou até relatórios de bugs — são muito apreciadas!
