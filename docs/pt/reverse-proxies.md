## Nginx

Este exemplo divide o Dispatcharr em blocos `location` separados — um para cada decisão de exposição — para que você possa publicar a API Xtream Codes na internet mantendo a interface web e os endpoints sem credenciais apenas em redes confiáveis.

A lista de redes confiáveis fica declarada uma única vez no bloco `server`. Cada `location` a herda, portanto tudo o que você não abrir explicitamente permanece privado, incluindo qualquer bloco adicionado depois. Um bloco se torna público ao declarar `allow all;`, o que substitui a lista herdada apenas para aquela `location`.

Da forma como está configurado, a internet pode acessar a API Xtream Codes (`player_api.php`, `panel_api.php`, `get.php`, `xmltv.php`), a reprodução Xtream Codes (`/live/`, `/movie/`, `/series/`, `/timeshift/`) e as URLs de imagens que os players precisam para logos e capas. Todo o restante permanece restrito às suas redes confiáveis: a interface web e sua página de login, `/api/`, o WebSocket, o proxy interno de streams em `/proxy/` e os endpoints diretos `/output/m3u`, `/output/epg` e `/hdhr/`.

??? example "Exemplo (clique para ver)"
    ```nginx
    # /etc/nginx/conf.d/dispatcharr.conf

    # Change the address once here; every location below points at it.
    upstream dispatcharr {
        server 10.0.0.10:9191;   # Adjust for your Dispatcharr host or IP
    }

    # "Connection: upgrade" for WebSockets, "close" for everything else.
    map $http_upgrade $dispatcharr_connection {
        default upgrade;
        ''      close;
    }

    server {
        listen 80;
        listen [::]:80;
        server_name dispatcharr.your.domain.com;   # Adjust for your domain
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        listen [::]:443 ssl;
        server_name dispatcharr.your.domain.com;   # Adjust for your domain

        ssl_certificate     /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

        # Streams and playlist uploads are not size-bound.
        client_max_body_size 0;

        # ===============================================================
        # Trusted networks
        #
        # Every location inherits this list, so the default for anything
        # not named below is "private only". A location opts out with its
        # own "allow all;", which replaces the whole list for that location
        # (nginx inherits allow/deny only into locations that declare none).
        #
        # Each block below is therefore one decision:
        #     allow all;   reachable from anywhere
        #     no allow     trusted networks only
        #
        # Add your VPN subnet if it falls outside these, and delete the
        # ranges you do not use.
        # ===============================================================
        allow 127.0.0.0/8;       # loopback
        allow 10.0.0.0/8;        # private
        allow 172.16.0.0/12;     # private
        allow 192.168.0.0/16;    # private
        allow ::1/128;           # loopback
        allow fc00::/7;          # unique local
        allow fe80::/10;         # link-local
        # allow 100.64.0.0/10;   # Tailscale and other CGNAT clients
        deny all;

        # Set once here and inherited by every location below. A location that
        # declares its own proxy_set_header drops all of these, so none of them do.
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $dispatcharr_connection;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header X-Forwarded-Port  $server_port;

        # ---------------------------------------------------------------
        # 1. Artwork. PUBLIC.
        # The XC API and the players hand out absolute image URLs on this
        # hostname, so remote clients must reach these or covers, logos,
        # and guide posters come up blank.
        #   /api/channels/logos/{id}/cache/                 channel logos
        #   /api/vod/vodlogos/{id}/cache/                   movie/series covers
        #   /api/vod/{movies|series|episodes}/{id}/image/   backdrops and stills
        #   /api/epg/programs/{id}/poster/                  Schedules Direct posters
        # No credentials, but nothing here is more than a picture, and
        # Dispatcharr's own nginx already caches them, so there is no second
        # cache layer here.
        # ---------------------------------------------------------------
        location ~ ^/api/(?:channels/logos/\d+/cache|vod/vodlogos/\d+/cache|vod/(?:movies|series|episodes)/\d+/image|epg/programs/\d+/poster)/?$ {
            allow all;

            proxy_pass http://dispatcharr;
        }

        # ---------------------------------------------------------------
        # 2. Xtream Codes API. PUBLIC.
        # Every one of these requires a username and the user's XC password
        # as query parameters, so publishing them is what lets a remote XC
        # player log in at all.
        #   player_api.php   handshake, categories, streams, VOD info
        #   panel_api.php    same, for clients that ask for it instead
        #   get.php          the M3U, containing /live/{user}/{pass}/ URLs
        #   xmltv.php        the guide
        # Because the playlist carries the user's own credentials, sharing
        # a get.php link shares that one account, and Settings > Users can
        # revoke it. This is the supported way to hand out a playlist. The
        # credential-free equivalents are in block 5.
        # ---------------------------------------------------------------
        location ~ ^/(?:player_api|panel_api|get|xmltv)\.php(?:/|$) {
            allow all;

            proxy_pass http://dispatcharr;

            # A full playlist or guide can take a while to build.
            proxy_read_timeout 300s;
            proxy_send_timeout 300s;
        }

        # ---------------------------------------------------------------
        # 3. Xtream Codes playback. PUBLIC.
        # The URLs handed out by block 2, credentials in the path.
        #   /live|/movie|/series/{user}/{pass}/...  live and VOD
        #   /timeshift/{user}/{pass}/...            catch-up, path form
        #   /streaming/timeshift.php                catch-up, query form
        # These stream from Dispatcharr directly; an XC client never needs
        # the /proxy/ routes in block 4.
        # ---------------------------------------------------------------
        location ~ ^/(?:(?:live|movie|series)/[^/]+/[^/]+/|timeshift/[^/]+/[^/]+/[^/]+/[^/]+/|streaming/timeshift\.php(?:/|$)) {
            allow all;

            proxy_pass http://dispatcharr;

            # Buffering off so nginx does not sit on stream data. The
            # timeouts are idle gaps against Dispatcharr, not a total
            # stream length: each resets whenever either side moves a
            # byte. A paused client is a different timer (send_timeout,
            # left at nginx's default) and is decided inside
            # Dispatcharr's own nginx, not here.
            proxy_buffering         off;
            proxy_request_buffering off;
            proxy_read_timeout      3600s;
            proxy_send_timeout      3600s;
        }

        # Optional, part of block 3: the legacy XC form "/{user}/{pass}/{id}",
        # which a few players use instead of "/live/{user}/{pass}/{id}".
        # Uncomment only if a client needs it. The lookahead keeps the app's
        # own prefixes out; without it the pattern also swallows three-segment
        # URLs like /api/channels/streams. It still catches any three-segment
        # web UI route, which then serves the (public) web UI shell.
        #
        # location ~ ^/(?!api/|proxy/|output/|hdhr/|admin/|ws/|static/|assets/|logos/)[^/]+/[^/]+/[^/]+$ {
        #     allow all;
        #
        #     proxy_pass http://dispatcharr;
        #
        #     proxy_buffering         off;
        #     proxy_request_buffering off;
        #     proxy_read_timeout      3600s;
        #     proxy_send_timeout      3600s;
        # }

        # ---------------------------------------------------------------
        # 4. Internal stream proxy. TRUSTED ONLY.
        #   /proxy/ts/stream/{uuid}                 live
        #   /proxy/vod/{movie|episode|series}/...   VOD
        #   /proxy/catchup/{uuid}                   catch-up
        # These are what the web UI player, the plain M3U, and the HDHR
        # lineup point at. They accept a UUID and no credentials, so anyone
        # holding the URL can stream; only Settings > Network Access >
        # Streams stands behind them. Add "allow all;" only alongside
        # block 5.
        # The patterns are deliberately narrow: the sibling stats/,
        # status/, stop/, and stop_client/ routes are admin-only and are
        # left to block 6. Quotes are required because of the {36}.
        # ---------------------------------------------------------------
        location ~ "^/proxy/(?:ts/stream/|vod/(?:movie|episode|series)/|catchup/[0-9a-fA-F-]{36})" {
            proxy_pass http://dispatcharr;

            # Same buffering and idle-timeout notes as block 3.
            proxy_buffering         off;
            proxy_request_buffering off;
            proxy_read_timeout      3600s;
            proxy_send_timeout      3600s;
        }

        # ---------------------------------------------------------------
        # 5. Plain outputs. TRUSTED ONLY.
        #   /output/m3u[/{profile}]   playlist
        #   /output/epg[/{profile}]   guide
        #   /hdhr/...                 HDHomeRun emulation, for Plex etc.
        # The prefix match covers every profile form under /hdhr/:
        # bare, /{channel_profile}/..., /output_profile/{id}/..., and
        # /{channel_profile}/output_profile/{id}/....
        # No credentials anywhere: the URL is the only thing needed, it
        # exposes every channel in the profile, and there is no per-user
        # revocation. Prefer block 2's get.php for anything leaving the
        # house. Dispatcharr also defaults Settings > Network Access >
        # M3U / EPG Endpoints to private ranges, so publishing this block
        # alone is not enough, which is deliberate.
        # ---------------------------------------------------------------
        location ~ ^/(?:output|hdhr)(?:/|$) {
            proxy_pass http://dispatcharr;

            proxy_read_timeout 300s;
            proxy_send_timeout 300s;
        }

        # ---------------------------------------------------------------
        # 6. Everything else. TRUSTED ONLY.
        # The web UI and its login page, /api/, the /ws/ WebSocket, Swagger,
        # DVR recording playback, and the admin-only stream control routes
        # left over from block 4. This is the whole management surface, and
        # the pieces are not separable: the login page is useless without
        # /api/ and /ws/ behind it.
        # Publishing this means publishing the login form. Dispatcharr's UI
        # network policy defaults to allowing every address, so this list is
        # the only thing in front of it unless you also narrow Settings >
        # Network Access > UI.
        # ---------------------------------------------------------------
        location / {
            proxy_pass http://dispatcharr;

            proxy_read_timeout 300s;
            proxy_send_timeout 300s;
        }
    }
    ```

!!! warning "Redes confiáveis são avaliadas pelo endereço que o nginx enxerga"
    Se houver um túnel, CDN ou outro proxy reverso na frente deste, todas as requisições chegarão a partir desse salto intermediário em vez do cliente real. Se esse salto tiver um endereço privado, a lista de redes confiáveis acabará liberando a internet inteira. Verifique seu log de acesso e confirme se os endereços registrados são realmente os dos clientes antes de confiar nessa regra.

    Se houver um salto intermediário na frente, recupere o endereço real do cliente no topo do bloco `server`, listando o endereço do salto (nunca o de um cliente):

    ```nginx
    set_real_ip_from  172.18.0.0/16;
    real_ip_header    X-Forwarded-For;
    real_ip_recursive on;
    ```

!!! note "Dica: compartilhe playlists com credenciais, não uma URL aberta"
    `/output/m3u` e `/output/epg` não exigem credenciais, entregam todos os canais do perfil e não podem ser revogados individualmente — por isso o exemplo acima os mantém privados. Já `get.php` e `xmltv.php` exigem usuário e senha XC, permitindo revogar o acesso de cada pessoa separadamente.

    1. Configure seu proxy reverso conforme mostrado acima
    2. No Dispatcharr em Settings > [Network Access](/Dispatcharr-Docs/system/#network-access), restrinja os M3U / EPG Endpoints apenas à sua rede local (exemplo: 192.168.1.0/24)
    3. Configure um usuário com senha XC na página [Users](/Dispatcharr-Docs/system/#users) se ainda não o fez
    4. Use o seguinte formato de link m3u para compartilhar com seus usuários: `https://hostname/get.php?username=XCUSERNAME&password=XCPASSWORD`
    5. E este formato para epg: `https://hostname/xmltv.php?username=XCUSERNAME&password=XCPASSWORD`

    Se mesmo assim você publicar as saídas diretas, publique também o bloco 4 junto com elas. `/output/m3u` e `/hdhr/lineup.json` entregam URLs de stream em `/proxy/ts/stream/`, então sem o bloco 4 a playlist é baixada mas nada reproduz. Clientes Xtream Codes nunca precisam de `/proxy/`; eles reproduzem diretamente a partir de `/live/`, `/movie/`, `/series/` e `/timeshift/`.

!!! note "Endereços IP de clientes dentro do Dispatcharr"
    As regras de Network Access do Dispatcharr, seus logs e os limites de conexão por usuário dependem do endereço IP do cliente. O Dispatcharr só confia em `X-Real-IP` e `X-Forwarded-For` quando a requisição chega de um proxy confiável (que por padrão inclui apenas faixas privadas). Se o seu proxy reverso alcançar o Dispatcharr a partir de um endereço público, defina `DISPATCHARR_TRUSTED_PROXIES` com esse endereço; caso contrário, todos os clientes serão registrados e filtrados como o próprio proxy.

---

## Pangolin
* Crie seu recurso como faria com qualquer outro no Pangolin
* Se você está hospedando o Dispatcharr no mesmo VPS (se estiver usando um VPS) que o Pangolin, certifique-se de defini-lo como recurso local e use 172.XX.X.X como IP, depois insira a porta. Caso contrário, configure normalmente
* Se quiser ativar o SSO do Pangolin para este recurso por segurança, faça isso na aba Authentication do seu novo recurso Dispatcharr

Para permitir que o Dispatcharr se conecte aos clientes quando protegido pelo SSO do Pangolin ou outro IdP que você adicionou, você precisa criar Bypass Rules. Veja abaixo a lista de regras necessárias. Uma vez salvas as regras abaixo, a WebUI do Dispatcharr estará protegida pelo seu SSO enquanto apps e serviços poderão se conectar via XC

* A "Action" será `Bypass Auth` para todas elas
* O "Match Type" será `Path` para todas elas

??? example "Regras de bypass (clique para ver)"

    * ```/player_api.php/*```
    * ```/get.php/*```
    * ```/xmltv.php/*```
    * ```/*/*/*.ts```
    * ```/proxy/ts/stream/*```
    * ```/proxy/vod/episode/*```
    * ```/proxy/vod/movie/*```
    * ```/api/channels/logos/*/cache/```
    * ```/api/vod/vodlogos/*/cache/```
    * ```/api/vod/movies/<number>/image/```
    * ```/api/vod/series/<number>/image/```
    * ```/api/vod/episodes/<number>/image/```
    * ```/api/epg/programs/<number>/poster/```
    * ```/live/*/*```
    * ```/movie/*/*```
    * ```/series/*/*```
    * ```/timeshift/*```
    * ```/streaming/timeshift.php```

    **(Opcional para acesso via URL HDHR, M3U e/ou EPG, não obrigatório se usar XC. Se estiver usando HDHR, M3U ou EPG, você deve restringir ainda mais nas [Settings > Network Access > M3U / EPG Endpoints)](/Dispatcharr-Docs/system/#network-access) do Dispatcharr. Caso contrário, seus links HDHR, M3U e/ou EPG ficarão publicamente acessíveis pela internet**
    
    * ```/hdhr/*```
    * ```/output/m3u/*```
    * ```/output/epg/*```

* Se quiser configurar GeoBlock para qualquer/todos os recursos, consulte a [documentação oficial](https://docs.pangolin.net/self-host/advanced/enable-geoblocking) do Pangolin para orientação

* Teste sua nova configuração navegando até o Dispatcharr em uma janela anônima ou privada. Você deve agora ser recebido com o painel de login do Pangolin ao acessar a WebUI quando não estiver autenticado, no entanto seus clientes ainda poderão se conectar para permitir o streaming

---

## Nginx Proxy Manager

Siga estes passos para configurar o acesso ao Dispatcharr através do Nginx Proxy Manager. Este guia pressupõe que o Nginx Proxy Manager já esteja configurado e com certificados SSL configurados. Configurar o Nginx Proxy Manager e certificados está fora do escopo deste guia. Você pode encontrar informações de configuração no [guia de instalação do Nginx Proxy Manager](https://nginxproxymanager.com/guide/) e [neste blog](https://medium.com/@life-is-short-so-enjoy-it/homelab-nginx-proxy-manager-setup-ssl-certificate-with-domain-name-in-cloudflare-dns-732af64ddc0b).

* Isso foi criado na versão 2.14.0 do Nginx Proxy Manager. Outras versões não foram testadas
* O domínio está oculto por privacidade. Você pode comprar um domínio ou criar um domínio de uso local. Configurar um domínio está fora do escopo, mas há muitos guias que cobrem isso

1. Configure o Nginx Proxy Manager. Consulte o link acima para instruções

1. Crie uma entrada DNS resolvendo o nome de domínio do Dispatcharr para o IP LAN do Nginx Proxy Manager
    * Este passo depende do roteador que você usa

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/proxy_ip.png)

1. Crie um novo proxy host no Nginx Proxy Manager

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/add_proxy_host.png)

1. Insira o nome de domínio criado no passo 2

1. Scheme: `http`

1. Forward Hostname/IP: `<Endereço IP do servidor Dispatcharr>`

1. Forward port: `9191`

1. Selecione `Websockets Support`

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/proxy_data.png)

    !!! note
        A configuração SSL personalizada adicionada no passo 14 também define o suporte a Websocket. Testamos com `Websocket Support` ativado e desativado e não notamos diferença

1. Selecione SSL (na aba superior sob `Edit Proxy Host`)

1. Escolha seu certificado SSL

    * Criar certificados SSL está fora do escopo deste guia. Consulte o [link acima](https://nginxproxymanager.com/guide/) para a documentação de instalação do Nginx Proxy Manager

    * Recomendamos configurar certificados SSL wildcard para seu domínio. Se usar Cloudflare para seu domínio, consulte [este guia](https://blog.jverkamp.com/2023/03/27/wildcard-lets-encrypt-certificates-with-nginx-proxy-manager-and-cloudflare/) para instruções

1. Selecione `Force SSL`

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/ssl.png)

1. Selecione a aba `Details`

1. Selecione o ícone de engrenagem para configuração personalizada do Nginx

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/details.png)


1. Cole o exemplo de configuração abaixo, certificando-se de alterar os nomes das variáveis conforme necessário. As variáveis estão entre <> e TODAS EM MAIÚSCULAS. Os valores a alterar são o IP do Nginx Proxy Manager e o IP do Dispatcharr

    ??? example "Exemplo (clique para ver)"
        ```nginx
        # Dispatcharr HTTPS Nginx Proxy Manager
        location ~ ^(/proxy/(vod|ts)/(stream|movie|episode)|/proxy/catchup/.*|/player_api.php|/xmltv.php|/api/channels/logos/\d+/cache|/api/vod/vodlogos/\d+/cache|/api/vod/movies/\d+/image|/api/vod/series/\d+/image|/api/vod/episodes/\d+/image|/api/epg/programs/\d+/poster|/(live|movie|series)/[^/]+/.*|/timeshift/[^/]+/[^/]+/[^/]+/[^/]+/.*|/streaming/timeshift\.php) {
            allow all;
            proxy_pass http://<ENDEREÇO IP DO DISPATCHARR>:9191;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'Origin, Content-Type, Accept';
        }

        # Restrict access.  In this instance all traffic to Dispatcharr flows through proxy.  You can add another allow block if you want to allow traffic not through the proxy. 
        location / {
            allow <ENDEREÇO IP DO NPM>/32;
            deny all;

            proxy_pass http://<ENDEREÇO IP DO DISPATCHARR>:9191;

            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "Upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'Origin, Content-Type
        Accept';
        }
        ```

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/custom_nginx_config.png)


1. Selecione `Save`

1. Verifique o acesso visitando o nome DNS do Dispatcharr no navegador. Verifique se o certificado SSL é válido.

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/cert.png)

1. Faça login e aproveite!

    ??? info "Captura de tela" 
        ![Add Proxy Host](../assets/nginx-proxy-manager-images/login.png)

        ![Add Proxy Host](../assets/nginx-proxy-manager-images/done.png)

    !!! note
        Se você apontar o Pangolin para o Nginx Proxy Manager como recurso, pode acessar o Dispatcharr através dele em vez de criar uma nova entrada.

---

## Caddy
Exemplo de configuração HTTPS (apenas caminhos XC e `/api/`, interface web não exposta, credenciais ocultadas dos logs).

??? example "Exemplo (clique para ver)"

```caddyfile
    {
            log {
                    output file /data/caddy/logs/caddy.log
                    level INFO
            }
            servers {
                    protocols h1 h2
                    timeouts {
                            read_header 10s
                    }
            }
    }

    example.domain.com {
            encode zstd gzip

            log {
                    output file /data/caddy/logs/caddy.log
                    level INFO
                    format filter {
                            wrap json
                            request>headers>X-Api-Key replace REDACTED
                            request>uri regexp (?i)api_?key=[^&]+ api_key=REDACTED
                            request>uri regexp password=[^&]+ password=REDACTED
                            request>uri regexp ^/(live|movie|series)/[^/]+/[^/]+/ /$1/REDACTED/REDACTED/
                            request>uri regexp ^/timeshift/[^/]+/[^/]+/ /timeshift/REDACTED/REDACTED/
                            request>uri regexp ^/[^/]+/[^/]+/([0-9]+(\.\w+)?)$ /REDACTED/REDACTED/$1
                    }
            }

            tls {
                    protocols tls1.2 tls1.3
            }

            header {
                    -Server
                    Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
                    X-Content-Type-Options "nosniff"
                    X-Frame-Options "SAMEORIGIN"
                    Referrer-Policy "no-referrer"
                    Permissions-Policy "camera=(), microphone=(), geolocation=()"
                    Content-Security-Policy "default-src 'none'; frame-ancestors 'none';"
            }

            @iptv {
                    # Caddy Regex for Dispatcharr /api/ Paths (non-XC)
                    #path_regexp ^(?:/api/(?:accounts/(?:token/(?:refresh/)?|users/(?:me/)?)|core/(?:version|settings)/|channels/(?:channels/(?:[^/]+/(?:streams/)?)?|groups/|profiles/(?:[^/]+/)?|logos/[^/]+/cache/|summary/|recordings/(?:[^/]+/(?:(?:file|stop|comskip)/)?)?|series-rules/(?:evaluate/)?)|epg/(?:grid|current-programs|epgdata|sources)/|epg/programs/(?:[^/]+/(?:poster/?)?)?|m3u/accounts/|vod/(?:categories/|vodlogos/[^/]+/cache/?|movies/(?:[^/]+/(?:(?:providers|provider-info|image)/?)?)?|series/(?:[^/]+/(?:(?:providers|provider-info|episodes|image)/?)?)?|episodes/(?:[^/]+/image/?)?)|proxy/hls/sessions/(?:[^/]+/)?|catchup/sessions/(?:[^/]+/(?:position/)?)?)|/proxy/hls/[^/]+/(?:index\.m3u8|[^/]+\.ts))$
                    # Caddy Regex for Dispatcharr /api/ and XC Paths
                    path_regexp ^(?:/api/(?:accounts/(?:token/(?:refresh/)?|users/(?:me/)?)|core/(?:version|settings)/|channels/(?:channels/(?:[^/]+/(?:streams/)?)?|groups/|profiles/(?:[^/]+/)?|logos/[^/]+/cache/|summary/|recordings/(?:[^/]+/(?:(?:file|stop|comskip)/)?)?|series-rules/(?:evaluate/)?)|epg/(?:grid|current-programs|epgdata|sources)/|epg/programs/(?:[^/]+/(?:poster/?)?)?|m3u/accounts/|vod/(?:categories/|vodlogos/[^/]+/cache/?|movies/(?:[^/]+/(?:(?:providers|provider-info|image)/?)?)?|series/(?:[^/]+/(?:(?:providers|provider-info|episodes|image)/?)?)?|episodes/(?:[^/]+/image/?)?)|proxy/hls/sessions/(?:[^/]+/)?|catchup/sessions/(?:[^/]+/(?:position/)?)?)|/player_api\.php|/xmltv\.php|/streaming/timeshift\.php|/timeshift/.*|/proxy/(?:ts/stream|vod/(?:movie|episode))/.*|/proxy/catchup/.*|/proxy/hls/[^/]+/(?:index\.m3u8|[^/]+\.ts)|/(?:live|movie|series)/[^/]+/.*|/[^/]+/[^/]+/[0-9]+(?:\.[^/.]+)?)$
            }

            handle @iptv {
                    reverse_proxy X.X.X.X:9191 {
                            header_up X-Real-IP {remote_host}
                            header_up Host {host}

                            transport http {
                                    versions 1.1 2
                                    read_timeout 3600s
                                    write_timeout 3600s
                            }
                    }
            }

            handle {
                    log_name view
                    respond "Forbidden" 403
            }
    }
```

## Alterando a porta do Dispatcharr
!!! note "Quer apenas usar outra porta, sem proxy reverso?"
    Se seu único objetivo é expor o Dispatcharr em uma porta diferente da `9191` e você não precisa de TLS, tela de login ou restrição de rede como acima, consulte [`DISPATCHARR_PORT`](installation.md#acessando-o-dispatcharr) no guia de Instalação.
