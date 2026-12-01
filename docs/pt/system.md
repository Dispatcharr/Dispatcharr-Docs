## Usuários
Na página de Usuários você pode criar e gerenciar todos os usuários do Dispatcharr. Existem 3 tipos de usuários:

1. Admin
    * Tem acesso total no Dispatcharr
    * Login XC ativado apenas se uma Senha XC estiver definida para o usuário
2. Standard User
    * Tem acesso à interface do Dispatcharr, mas apenas às páginas Channels, TV Guide e Settings
        * Acesso à interface do Dispatcharr é concedido para todos os canais
    * Pode permitir acesso a todos os Channel Profiles ou restringir a um subconjunto
        * Restrições se aplicam apenas para acesso via XC
    * Em Settings, só pode alterar configurações de interface
    * Login XC ativado apenas se uma Senha XC estiver definida para o usuário
    * Opcionalmente oculta canais marcados como "Mature Content" nas configurações do usuário
    * Opcionalmente define limites de stream nas configurações do usuário
3. Streamer
    * Sem acesso à interface do Dispatcharr
    * Este nível de usuário é apenas para login XC
    * Opcionalmente oculta canais marcados como "Mature Content" nas configurações do usuário
    * Opcionalmente define limites de stream nas configurações do usuário

* "<i data-lucide="square-plus" style="color: White; width: 18px;"></i> Add User" - Clique neste botão para adicionar um novo usuário
* Coluna Actions
    * <i data-lucide="square-pen" style="color: gold; width: 18px;"></i> ícone de edição para editar a conta de usuário associada
    * Aba Account - Defina o nome de usuário, e-mail (opcional), nome, sobrenome e senha da interface do usuário
    * Aba Permissions
        * User Level - Admin, Standard User ou Streamer (veja acima)
        * Stream Limit - Número de conexões simultâneas permitidas (0 para ilimitado)
        * Channel Profiles - Qual conjunto de canais o usuário poderá acessar
        * Allowed Provider Profiles - Limita quais contas M3U este usuário pode utilizar quando o Dispatcharr entrega uma URL do provedor (Redirect ao vivo/catch-up via perfil efetivo do canal, e VOD quando o padrão do sistema for Redirect). Sem restrição permite todos os perfis. Limpar a lista nega todos os perfis de provedor
            * Observe que esta configuração só tem efeito quando o perfil de stream `Redirect` está em uso
        * Hide Mature Content - Ative para ocultar canais e VOD marcados como conteúdo adulto (usuários administradores não são afetados)
        * Enable Catchup - Quando desativado, este usuário não pode acessar endpoints de timeshift ou catch-up, e seus canais não são anunciados como compatíveis com catch-up
        * Enable Movies - Ativa/desativa o acesso a filmes em VOD. Ativado por padrão
        * Enable Series - Ativa/desativa o acesso a séries em VOD. Ativado por padrão
        * DVR Access - None: sem página de DVR nem reprodução. View: assistir às gravações dos canais aos quais tem acesso (padrão). Manage: criar, excluir e gerenciar gravações e regras como um administrador nos endpoints de DVR. Contas Streamer são excluídas do DVR
    * Aba EPG Defaults - Especifique quantos dias passados e futuros de dados de EPG incluir
    * Aba API & XC
        * XC Password - (deixe em branco para sem acesso XC)
        * Output Format Override - Sobrescreve o formato de saída padrão do sistema para este usuário. Limpe para usar o padrão do sistema
        * Output Profile Override - Perfil de transcodificação pré-entrega aplicado aos streams para este usuário. Limpe para não usar transcodificação
        * Allowed IPs - Restringe todo o acesso para este usuário por IP. Deixe vazio para herdar as configurações globais
        * API Key - Regenere ou revogue uma chave de API para este usuário. Os botões à direita da chave permitem copiá-la como QR code ou para a área de transferência
    * Aba App Data - Aplicativos de terceiros podem armazenar um pequeno bloco JSON sob uma chave única para este usuário. Limpar remove o que o aplicativo salvou; isso não revoga chaves de API
* <i data-lucide="square-minus" style="color: red; width: 18px;"></i> ícone de exclusão para remover o usuário associado
* <i data-lucide="link" style="color: white; width: 18px;"></i> copiar URLs XC e/ou detalhes específicos do usuário para a área de transferência

## Gerenciador de Logos
Na página do Gerenciador de Logos você pode enviar e gerenciar logos.
!!! info
    O Dispatcharr também escaneará automaticamente `/data/logos` para arquivos existentes

## Logs
Liste, visualize e baixe arquivos de log

* Clique em um log para visualizá-lo no navegador
  * Cores por severidade, filtro por nível / categoria / busca, atualização automática e rolagem virtualizada para arquivos grandes
* A entrada Logs na navegação é omitida quando nenhum coletor está em execução

## Configurações

### Configurações de Interface
* Table Size - Defina o tamanho das linhas de canal em "Channels"
* Pin Table Headers - Alterna se deve manter os cabeçalhos da tabela visíveis ao rolar
* Time format - Defina a exibição do horário para formato de 12 horas ou 24 horas
* Date format - Defina o formato de exibição de data preferido
* Time Zone - Defina seu fuso horário preferido
* Web Player Output Profile - Perfil de saída aplicado ao pré-visualizar streams no player do navegador

### Navegação
Arraste e solte para reordenar os itens da barra de navegação lateral, ou clique no <i data-lucide="eye" style="color: LightGray; width: 18px;"></i> para alternar a visibilidade
* System não pode ser ocultado
* Clique no botão `Reset to Default` na parte inferior da seção Navigation para restaurar os padrões

### Configurações de Stream
* Default User-Agent - Defina o User-Agent padrão
* Default Stream Profile - Defina o Perfil de Stream padrão
* Default Output Format - Formato do contêiner usado ao fazer proxy de streams. MPEG-TS é amplamente compatível com players de mídia e dispositivos; fMP4 tem melhor suporte para codecs modernos como AV1 e é preferido por alguns clientes mais recentes. HLS fornece uma playlist segmentada para players nativos da Apple e reprodução na web.
* HDHR Default Output Profile - Um perfil de saída que é aplicado a todas as URLs de stream HDHR por padrão (pode ser sobrescrito modificando a URL de saída HDHR). Quando limpo, os streams são servidos como estão (pass-through)
* HDHR Default Output Format - Sobrescreve o Default Output Format para URLs de stream HDHR. A maioria dos clientes HDHR espera MPEG-TS
* M3U Hash Key - Defina como fazer o hash do seu M3U. Isso afeta a limpeza de streams obsoletos.
    * A configuração padrão faz hash na URL. As opções disponíveis incluem:
        * Name
        * URL - Para contas XC, o hash do stream usa o stream_id estável em vez da URL ao fazer o hash, garantindo que streams XC mantenham sua identidade e associações de canal mesmo quando as credenciais da conta ou URLs do servidor mudam
        * TVG-ID
        * M3U ID
        * Group
    * O stream original desaparecerá do Dispatcharr de acordo com sua configuração de Stale Stream Retention (days) para sua conta M3U
    !!! note
        Certifique-se de clicar no botão `Save` após fazer quaisquer alterações na M3U Hash Key.
    !!! example
        Seu provedor muda regularmente os nomes de certos streams PPV, mas você tem canais configurados para esses streams e não quer que o stream seja excluído devido à limpeza de streams obsoletos. Como o provedor está mudando o nome do stream, mas não a URL ou TVG-ID, você define sua chave de hash M3U para apenas `URL` e `TVG-ID`

### Configurações de Proxy
Cada configuração de proxy afeta todos os perfis de stream, com exceção do redirect

* Buffering Timeout - Tempo máximo (em segundos) para esperar buffering antes de trocar de stream
* Buffering Speed - Limiar de velocidade abaixo do qual o buffering é detectado (1.0 = velocidade normal)
* Channel Shutdown Delay - Atraso em segundos após o último espectador se desconectar antes de parar o canal
* New Client Buffer (seconds) - Segundos de buffer recebido para começar atrás do ao vivo quando um novo cliente se conecta (0 = começa no ao vivo). Nota: este é o tempo de recebimento do chunk, não a duração do vídeo

*Configurações avançadas*

* Stream Startup Timeout - Segundos sem dados após uma conexão ser aberta antes de tentar o próximo stream. Cada nova conexão recebe esse tempo limite até enviar dados. Se não houver outro stream para tentar, o canal continua aguardando até o Channel Initialization Timeout. Mantenha este valor menor que o Channel Initialization Timeout para que a troca ocorra antes de o cliente ser desconectado
* Stream Idle Timeout - Segundos sem dados de um stream que já enviou dados antes de considerá-lo travado
* Buffer Chunk TTL - Tempo de vida para chunks de buffer em segundos (por quanto tempo os dados do stream são armazenados em cache)
* Channel Initialization Timeout - Tempo máximo que um canal pode levar conectando e alternando entre streams de failover antes de desistir durante a inicialização
* Client Connect Grace Period - Tempo que um canal pronto e sem espectadores permanece ativo aguardando o primeiro cliente
* Max Connection Attempts - Quantas vezes o proxy ao vivo tenta abrir uma URL de stream antes de fazer failover para a próxima
* Stream Retry Timeout - Tempo que a inicialização do canal aguarda por uma conexão livre no provedor quando todos os perfis M3U ativos já estão no limite de conexões (por exemplo, quando um player abre o próximo canal antes de a conexão anterior terminar de fechar)
* Validate Redirect URLs - Antes do redirecionamento (Redirect), testa a URL do provedor com uma requisição HEAD (e depois GET) e tenta streams alternativos se falhar. Desative para provedores que encerram conexões de teste ou adicionam latência na troca de canal. O teste de failover é ignorado quando desativado

### Perfis de Stream
Um Perfil de Stream define os parâmetros de processamento e saída que o Dispatcharr usa ao entregar o stream de um canal. Esse stream pode ser entregue diretamente a um cliente ou processado posteriormente por perfis de saída.

| Perfil de Stream | [Suporte a Proxy <br>(buffer, suporte VPN, etc.)](/Dispatcharr-Docs/system/#proxy-settings) | [Suporte a streams<br> de fallback](/Dispatcharr-Docs/channels/#fallback-streams) | [Suporte a stats<br> de stream](/Dispatcharr-Docs/stats/#stats) | Recursos do sistema |
| ---------------- | :-----------------------------------------------------------------------: | :-----------------------------------------------------------------------: | :-----------------------------------------------------------------------: | :-------------------: |
| ffmpeg           | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Baixo                 |
| Proxy            | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | Muito baixo           |
| Redirect         | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | Muito baixo           |
| streamlink       | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Baixo                 |
| VLC              | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Baixo                 |
| Custom ffmpeg    | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Baixo a Muito Alto    |
| Custom VLC       | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Baixo a Muito Alto    |
| yt-dlp           | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Baixo                 |

!!! note
    <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> = Suporte completo
    <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i> = Suporte parcial
    <i data-lucide="square-x" style="color: red; width: 18px;"></i> = Sem suporte

* Existem 5 perfis de stream padrão com a capacidade de criar seus próprios perfis personalizados
    * ffmpeg - O Dispatcharr fará proxy de streams via ffmpeg. Nenhuma transcodificação ocorre com o perfil de stream ffmpeg padrão, ele apenas faz remux dos streams. Usa mais recursos do sistema que o proxy
    * Proxy - Faz proxy dos streams originais, permitindo que você use os recursos do Dispatcharr (streams redundantes por canal), e adiciona um leve buffer para ajudar na estabilidade do stream. Usa menos recursos do sistema que o ffmpeg.
        
        !!! note
            O Proxy faz fallback para o perfil de stream ffmpeg padrão se o stream de origem não for mpegts
            
    * Redirect - Redireciona a URL original do stream M3U para o seu cliente. Não há proxy com este perfil
    * streamlink - Para streams personalizados baseados nos serviços suportados pelo [streamlink](https://streamlink.github.io/)
    * VLC - O Dispatcharr fará proxy de streams via VLC. Nenhuma transcodificação ocorre com o perfil de stream VLC padrão, ele apenas faz remux dos streams. Usa mais recursos do sistema que o proxy
* Perfis de Stream Personalizados - crie seu próprio perfil de stream personalizado clicando no botão "Add Stream Profile" na página de Configurações
    * Name - um nome para seu perfil de stream
    * Command - FFmpeg, Streamlink, VLC, yt-dlp, ou Custom
    * Custom Command (apenas para Custom) - Insira o nome do executável (ex.: ffmpeg) ou o caminho completo (ex.: /usr/local/bin/mycmd)
    * Parameters - Defina seus parâmetros personalizados para [FFmpeg](https://ffmpeg.org/ffmpeg.html), [Streamlink](https://streamlink.github.io/cli.html), [VLC](https://wiki.videolan.org/VLC_command-line_help/) ou [yt-dlp](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#output-template)
        * Os parâmetros de linha de comando do Dispatcharr suportam `{channelName}`, `{tvgId}`, `{streamUrl}`, `{userAgent}` e `{channelId}`
    * User-Agent - Defina o user-agent padrão para este perfil de stream


#### Visualização de Perfis de Stream
```mermaid
flowchart LR
 subgraph D["Dispatcharr"]
        SP[/"Perfil de Stream <br> V: HEVC, A: AC3"/]
  end
    PR["`**Stream de origem do provedor** <br> V: H264, A: EAC3`"] --> SP
    SP --> CTI(("📺<br/>Tivimate"))
```

### Perfis de Saída
Os perfis de saída pegam a saída do perfil de stream e transcodificam para qualquer cliente que solicitar um perfil de saída. Permite personalizar a saída do stream via URL HDHR, URL M3U e/ou por usuário XC. Um processo de transcodificação é executado por par (canal, perfil) ativo e todos os clientes solicitantes compartilham o buffer de saída resultante.

Ao contrário dos perfis de stream, os perfis de saída precisam usar `pipe:0` como entrada e `pipe:1` como saída nos parâmetros do ffmpeg. A saída deve estar no formato MPEG-TS (`-f mpegts`).


#### Visualização de Perfis de Saída <span id="visual-output-profiles"></span> [<i data-lucide="link" style="color: Grey; width: 18px;"></i>](#visual-output-profiles)
```mermaid
flowchart TB
 subgraph D["Dispatcharr"]
        SP[/"Perfil de Stream <br> V: H264, A: AC3"/]
        OU{"Perfil de saída 1 <br> V: HEVC, A: AC3"}
        OU2{"Perfil de saída 2 <br> V: H264, A: AAC"}
  end
    SP --> OU & OU2 & CTI(("📺<br/>Tivimate"))
    OU -- "HDHR-URL/output_profile/1" --> CPL(("Plex"))
    OU -- "M3U-URL?output_profile=1" --> CJE(("Jellyfin"))
    OU2 -- Usuário XC do Dispatcharr --> CDW(("🖥️<br/>Dispatcharr Web Player"))
    PR["`**Stream de origem do provedor** <br> V: H264, A: EAC3`"] --> SP
```

!!! note "Caso de uso comum"
    Um perfil que converte áudio AC3 para AAC para clientes de navegador e mobile enquanto o stream nativo (AC3 intacto) continua servindo Plex/Emby/Jellyfin.

!!! example
    `-i pipe:0 -c:v libx264 -b:v 2000k -vf scale=-2:720 -c:a copy -f mpegts pipe:1`

### Configurações de DVR
* Enable Comskip (remover comerciais após gravação) - Ativar ou desativar
* Custom comskip.ini path - Insira um caminho personalizado ou deixe em branco para usar os padrões integrados.
* Select comskip.ini - Clique neste botão para selecionar, enviar e usar um comskip.ini personalizado no Dispatcharr
* DVR Output Profile - Perfil de saída aplicado ao capturar uma gravação. Deixe sem definição para gravar a fonte como está
* Start early (minutes) - Comece a gravar este número de minutos antes do início agendado.
* End late (minutes) - Continue gravando este número de minutos após o fim agendado.
* TV Path Template - Suporta `{show}`, `{season}`, `{episode}`, `{sub_title}`, `{channel}`, `{year}`, `{start}`, `{end}`. Use especificadores de formato como `{season:02d}`. Caminhos relativos ficam sob seu diretório de biblioteca.
* TV Fallback Template - Template usado quando um episódio não tem temporada/episódio. Suporta `{show}`, `{start}`, `{end}`, `{channel}`, `{year}`.
* Movie Path Template - Suporta `{title}`, `{year}`, `{channel}`, `{start}`, `{end}`. Caminhos relativos ficam sob seu diretório de biblioteca.
* Movie Fallback Template - Template usado quando os metadados do filme estão incompletos. Suporta `{start}`, `{end}`, `{channel}`.

!!! note 
    <span id="recording-location"></span>[<i data-lucide="link" style="color: Grey; width: 18px;"></i>](#recording-location) As gravações são salvas na pasta `/data/recordings` de acordo com suas configurações de template. Você pode querer usar bind mounts do docker compose para salvar gravações em um local diferente no seu host

    !!! example
        ```yaml
        volumes:
          - dispatcharr_data:/data
          - host_path/media:/data/recordings
        ```

### Configurações de EPG
* Minimum guide history (days) - Cada canal mantém pelo menos este número de dias de programas que já terminaram. 0 não mantém nenhum, a menos que os dias de catch-up do canal sejam maiores
* Maximum guide history (days) - Limite máximo de quantos dias de programas encerrados são mantidos e até quanto tempo no passado um cliente EPG pode solicitar
* Default days back - Dias passados incluídos quando um cliente não solicita e o usuário não definiu Days back. 0 significa nenhum programa passado. Não pode exceder o máximo
* Default days forward - Dias futuros incluídos quando um cliente não solicita e o usuário não definiu Days forward. 0 significa todos os programas futuros armazenados

### User-Agents
No contexto de IPTV, um user agent é uma string de texto que identifica o aplicativo cliente (ex.: um player como Kodi ou VLC) ao servidor IPTV. Está incluído nos cabeçalhos HTTP das requisições enviadas pelo cliente ao servidor, informando o servidor sobre o tipo de dispositivo e software usado para acessar o stream IPTV. User-Agents padrão do Dispatcharr estão disponíveis para VLC, Chrome e TiviMate.

* Adicione seu próprio User-Agent clicando no botão "<i data-lucide="square-plus" style="color: White; width: 18px;"></i> Add User-Agent" na página de Configurações
    * Name - um nome para seu user-agent
    * User-Agent - O texto para incluir na string do seu user-agent
    * Description - (Opcional) uma descrição do user-agent para seu próprio uso

### Acesso à Rede
Permite restringir o acesso ao Dispatcharr por faixa CIDR. Você pode inserir múltiplas faixas CIDR separadas por vírgulas. 0.0.0.0/0 permite todos os IPs
!!! example
    | Faixa CIDR     | Número de IPs | Exemplo de intervalo            |
    | -------------- | :-----------: | ----------------------------- |
    | 192.168.1.0/32 | 1             | 192.168.1.0 (IP único)         |
    | 192.168.1.0/24 | 256           | 192.168.1.0 - 192.168.1.255   |
    | 192.168.1.0/16 | 65.536        | 192.168.0.0 - 192.168.255.255 |
    
* M3U / EPG Endpoints - Limita o acesso às URLs M3U, EPG e HDHR (configuração padrão permite acesso apenas em redes locais)
* Stream Endpoints - Limita o acesso à rede para URLs de stream, incluindo URLs de stream XC
* XC API - Limita o acesso à API XC
* UI - Limita o acesso à interface do Dispatcharr
    
!!! tip
    Para bloquear totalmente o acesso para qualquer um dos itens acima, use o endereço `127.0.0.1/32` (NÃO use para UI!)

### Configurações do Sistema
* Maximum System Events - Configure quantos eventos do sistema (início/parada de canal, buffering, etc.) manter no banco de dados (mínimo: 10, máximo: 1000). Os eventos são exibidos na página Stats.
* Persist Logs to File - Grava logs em disco para a página Logs (os logs são gravados em `/data/logs`)
* Maximum Log File Size (MB) - Define o limite de tamanho em MB para os arquivos de log. O log será rotacionado quando ultrapassar esse tamanho
* Log Files Kept - Quantos arquivos de log manter antes de o mais antigo ser excluído
* Preferred Region - Defina sua região preferida
* Auto Import Mapped Files - Ativar/desativar importação automática de arquivos M3U ou dados xml de EPG de /data/epgs e/ou /data/m3us
* Enable IP Lookup - Ativa/desativa a busca e exibição do IP público e da bandeira do país da instância na barra lateral
* Enable Catchup - Quando desativado, os endpoints de timeshift e catch-up são bloqueados para todos os usuários, e os canais não são anunciados como compatíveis com catch-up para os clientes. A capacidade de catch-up ainda é exibida na interface web

### Autenticação via Proxy Reverso
Ative Reverse Proxy Auth para trocar um cabeçalho de identidade configurado (como X-Forwarded-User, X-Auth-Request-User ou Cf-Access-Authenticated-User-Email) por tokens JWT padrão.
* Permanece desativado até que `DISPATCHARR_TRUSTED_PROXIES` nomeie explicitamente o proxy
* O proxy deve remover cabeçalhos de identidade enviados pelo cliente antes de encaminhar a requisição

### Limites de Usuário
* Terminate on Limit Exceeded - Marque para ativar limites de stream do usuário com base nos critérios abaixo
* Prioritize Single Client Channels - preferir liberar streams em canais que apenas aquele usuário está assistindo
* Ignore Same-Channel Connections - contar múltiplas conexões ao mesmo canal ao vivo como um stream para o limite
* Terminate Oldest - Marque para priorizar a finalização do stream mais antigo quando os limites forem excedidos. Desmarcado prioriza o stream mais recente

### Segurança de Conexão
Exibe o status atual de criptografia TLS para conexões Redis e PostgreSQL. Esta seção é visível apenas no [modo de implantação modular](/Dispatcharr-Docs/installation/#modular-deployment).

* **Encryption** - Se o TLS está ativado para a conexão
* **Server Verification** (Redis) / **Verification Mode** (PostgreSQL) - Se a identidade do servidor é verificada usando um certificado CA
* **Mutual TLS** - Se o Dispatcharr autentica no servidor usando um certificado de cliente

!!! note
    Segurança de Conexão é somente leitura. O TLS é configurado via variáveis de ambiente no arquivo docker compose. Consulte [Segurança de Conexão](connection-security.md) na seção Avançado para detalhes de configuração.

### Backup e Restauração
Criar, agendar e restaurar backups

* Schedule backups - Ative para definir uma programação regular de backups
* Advanced (Cron Expression) - Ative para definir uma expressão cron para backups agendados. Expressões cron permitem controle mais granular sobre as programações de backup.

    !!! examples
        `0 3 * * *` - Todos os dias às 3:00 da manhã
        `0 2 * * 0` - Todo domingo às 2:00 da manhã
        `0 */6 * * *` - A cada 6 horas
        `30 14 1 * *` - Dia 1 de cada mês às 14:30
        
* Retention - O número de backups a manter. O backup mais antigo será excluído quando um novo backup for criado que exceda este número. Defina como 0 para reter todos os backups antigos.
