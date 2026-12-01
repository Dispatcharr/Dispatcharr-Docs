## Usuarios { #users }
Desde la página Users puedes crear y administrar todos los usuarios de Dispatcharr. Hay 3 tipos de usuarios:

1. Admin
    * Tiene acceso total en Dispatcharr
    * El login XC solo está habilitado si se define una XC Password para el usuario
2. Standard User
    * Tiene acceso a la UI de Dispatcharr, pero solo a las páginas Channels, TV Guide y Settings
        * El acceso a la UI de Dispatcharr se concede para todos los canales
    * Puede permitir acceso a todos los Channel Profiles o restringirlo a un subconjunto
        * Las restricciones solo aplican al acceso mediante XC
    * En Settings, solo puede cambiar UI settings
    * El login XC solo está habilitado si se define una XC Password para el usuario
    * Opcionalmente puede ocultar canales marcados como "Mature Content" en user settings
    * Opcionalmente puede definir límites de streams en user settings
3. Streamer
    * No tiene acceso a la UI de Dispatcharr
    * Este nivel de usuario es solo para login XC
    * Opcionalmente puede ocultar canales marcados como "Mature Content" en user settings
    * Opcionalmente puede definir límites de streams en user settings

* Haz clic en "<i data-lucide="square-plus" style="color: White; width: 18px;"></i> Add User" para agregar un usuario.
* Columna Actions
    * Usa el ícono <i data-lucide="square-pen" style="color: gold; width: 18px;"></i> para editar la cuenta.
    * Pestaña Account. Define el nombre de usuario, correo electrónico opcional, nombre, apellido y contraseña de la interfaz.
    * Pestaña Permissions
        * User Level - Elige Admin, Standard User o Streamer.
        * Stream Limit - Define el número de conexiones simultáneas permitidas. Usa 0 para permitir conexiones ilimitadas.
        * Channel Profiles - Define a qué conjuntos de canales puede acceder el usuario.
        * Allowed Provider Profiles - Limita las cuentas M3U que el usuario puede usar cuando Dispatcharr le entrega una URL del proveedor. Se aplica a TV en vivo y catch-up cuando el perfil efectivo del canal es Redirect, y a VOD cuando Redirect es el perfil predeterminado. La opción Unrestricted permite todos los perfiles. Si vacías la lista, bloqueas todos los perfiles de proveedor.
        * Hide Mature Content - Oculta canales y VOD marcados como contenido para adultos. No afecta a administradores.
        * Enable Catchup - Si lo desactivas, el usuario no puede acceder a los endpoints de timeshift o catch-up y los canales se anuncian sin compatibilidad con catch-up.
        * Enable Movies - Controla el acceso a películas VOD. Está habilitado por defecto.
        * Enable Series - Controla el acceso a series VOD. Está habilitado por defecto.
        * DVR Access - None oculta la página de DVR e impide la reproducción. View (valor predeterminado) permite ver grabaciones de los canales a los que el usuario tiene acceso. Manage permite crear, borrar y gestionar grabaciones y reglas con permisos de administrador en los endpoints del DVR. Las cuentas Streamer no tienen acceso al DVR.
    * Pestaña EPG Defaults. Especifica cuántos días pasados y futuros de guía se incluyen.
    * Pestaña API & XC
        * XC Password - Deja el campo vacío para deshabilitar el acceso XC.
        * Output Format Override - Cambia el formato de salida del sistema para este usuario. Borra el valor para volver al predeterminado.
        * Output Profile Override - Aplica un perfil de transcodificación antes de entregar el stream al usuario. Borra el valor para desactivar la transcodificación.
        * Allowed IPs - Restringe el acceso del usuario por IP. Deja el campo vacío para heredar la configuración global.
        * API Key - Regenera o revoca la clave API del usuario. Los botones junto a la clave permiten copiarla como código QR o como texto.
    * Pestaña App Data. Las aplicaciones de terceros pueden guardar un pequeño objeto JSON para este usuario con una clave única. Al borrarlo, eliminas los datos guardados por la aplicación. Las claves API siguen vigentes.
* Usa el ícono <i data-lucide="square-minus" style="color: red; width: 18px;"></i> para eliminar al usuario.
* Usa el ícono <i data-lucide="link" style="color: white; width: 18px;"></i> para copiar al portapapeles las URLs o los detalles de XC del usuario.

## Administrador de logos { #logo-manager }
Desde la página Logo Manager puedes subir y administrar logos.
!!! info "Información"
    Dispatcharr también escaneará automáticamente `/data/logos` en busca de archivos existentes

## Registros { #logs }
Consulta y descarga archivos de registro.

* Haz clic en un registro para abrirlo en el navegador.
    * Puedes ver colores por gravedad, filtrar por nivel, categoría o texto y activar la actualización automática. Los archivos grandes usan desplazamiento virtual.
* La opción Logs se oculta si no hay un recolector activo.

## Configuración { #settings }

### Configuración de la interfaz { #ui-settings }
* Table Size - Define el tamaño de las filas de canales en "Channels"
* Pin Table Headers - Alterna si se mantienen visibles los encabezados de tabla al desplazarte
* Time format - Define la visualización de la hora en formato de 12 o 24 horas
* Date format - Elige el formato de fecha
* Time Zone - Define tu time zone preferida
* Web Player Output Profile - Output profile aplicado al previsualizar streams en el reproductor del navegador

### Navegación { #navigation }
Arrastra y suelta para reordenar los elementos de navegación de la barra lateral, o haz clic en <i data-lucide="eye" style="color: LightGray; width: 18px;"></i> para alternar la visibilidad
* System no se puede ocultar
* Haz clic en el botón `Reset to Default` al final de la sección Navigation para restaurar los valores predeterminados

### Configuración de streams { #stream-settings }
* Default User-Agent - Define el User-Agent predeterminado
* Default Stream Profile - Define el Stream Profile predeterminado
* Default Output Format - Formato de contenedor usado al hacer proxy de streams. MPEG-TS es compatible con muchos reproductores y dispositivos. fMP4 admite mejor códecs modernos como AV1 y algunos clientes nuevos lo prefieren. HLS ofrece una lista segmentada para reproductores nativos de Apple y reproducción web
* HDHR Default Output Profile - Un output profile que se aplica de forma predeterminada a todas las URLs de stream HDHR (puede sobrescribirse modificando la URL de salida HDHR). Cuando se borra, los streams se sirven tal cual (pass-through)
* HDHR Default Output Format - Cambia el formato de salida de las URLs de stream HDHR. La mayoría de los clientes HDHR esperan MPEG-TS.
* M3U Hash Key - Define cómo generar el hash de tu M3U. Esto afecta la limpieza de streams obsoletos.
    * La configuración predeterminada usa hash sobre URL. Las opciones disponibles incluyen:
        * Name
        * URL - Para cuentas XC, el hash del stream usa el stream_id estable en lugar de la URL al hacer hashing, lo que garantiza que los streams XC mantengan su identidad y asociaciones de canales incluso cuando cambian las credenciales de cuenta o URLs del servidor
        * TVG-ID
        * M3U ID
        * Group
    * El stream original desaparecerá de Dispatcharr según la configuración Stale Stream Retention (days) de tu cuenta M3U
    !!! note "Nota"
        Asegúrate de hacer clic en el botón `Save` después de hacer cualquier cambio en M3U Hash Key.
    !!! example "Ejemplo"
        Tu proveedor cambia regularmente los nombres de ciertos streams PPV, pero tienes canales configurados para esos streams y no quieres que se eliminen durante la limpieza de streams obsoletos. Como el proveedor cambia el nombre del stream, pero no la URL ni el TVG-ID, defines tu M3U hash key solo como `URL` y `TVG-ID`

### Configuración del proxy { #proxy-settings }
Estos ajustes se aplican a todos los perfiles de stream excepto Redirect.

* Buffering Timeout - Tiempo máximo, en segundos, que puede durar el buffering antes de cambiar de stream.
* Buffering Speed - Umbral de velocidad por debajo del cual se detecta buffering (1.0 equivale a la velocidad normal).
* Channel Shutdown Delay - Segundos que se mantiene el canal activo después de que se desconecta el último espectador.
* New Client Buffer (seconds) - Segundos de datos recibidos que se usan como buffer inicial al conectar un cliente. Con 0, el cliente empieza en vivo. Se mide el tiempo de recepción de los fragmentos, no la duración del video.

*Ajustes avanzados*

* Stream Startup Timeout - Segundos sin recibir datos tras abrir una conexión antes de intentar el siguiente stream. El plazo se aplica a cada conexión nueva hasta que recibe datos. Si no hay otro stream, el canal espera hasta el límite de Channel Initialization Timeout. Usa un valor menor que ese límite para permitir el cambio antes de desconectar el cliente.
* Stream Idle Timeout - Segundos sin datos antes de considerar bloqueado un stream que ya había enviado datos.
* Buffer Chunk TTL - Tiempo en segundos que se conservan los fragmentos del stream en el buffer.
* Channel Initialization Timeout - Tiempo máximo para conectar el canal y probar streams de respaldo durante el inicio.
* Client Connect Grace Period - Tiempo que un canal listo y sin espectadores espera al primer cliente.
* Max Connection Attempts - Número de intentos del proxy en vivo para abrir la URL de un stream antes de probar la siguiente.
* Stream Retry Timeout - Tiempo que espera el canal al iniciarse si todos los perfiles M3U activos alcanzaron el límite de conexiones del proveedor. Por ejemplo, cuando el reproductor abre el siguiente canal antes de que se cierre la conexión anterior.
* Validate Redirect URLs - Antes de redirigir, comprueba la URL del proveedor con HEAD y luego GET si hace falta. Si falla, prueba streams alternativos. Desactiva esta opción si el proveedor cierra las conexiones de prueba o si la comprobación retrasa el cambio de canal. Al desactivarla, se omiten las comprobaciones de respaldo.

### Perfiles de stream { #stream-profiles }
Un perfil de stream define cómo procesa y entrega Dispatcharr el stream de un canal. El cliente puede recibirlo directamente o un perfil de salida puede procesarlo antes de la entrega.

| Perfil de stream | [Compatibilidad con proxy <br>(buffer, VPN, etc.)](#proxy-settings) | [Streams de respaldo](/Dispatcharr-Docs/channels/#fallback-streams) | [Estadísticas del stream](/Dispatcharr-Docs/stats/#stats) | Recursos del sistema |
| -------------- | :-----------------------------------------------------------------------: | :-----------------------------------------------------------------------: | :-----------------------------------------------------------------------: | :-------------------: |
| ffmpeg         | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Bajo                   |
| Proxy          | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | Muy bajo              |
| Redirect       | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | <i data-lucide="square-x" style="color: red; width: 18px;"></i>           | Muy bajo              |
| streamlink     | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Bajo                   |
| VLC            | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Bajo                   |
| ffmpeg personalizado  | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Bajo to Very High      |
| VLC personalizado     | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i>  | Bajo to Very High      |
| yt-dlp         | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | Bajo                   |

!!! note "Nota"
    <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> = Soporte completo
    <i data-lucide="triangle-alert" style="color: yellow; width: 18px;"></i> = Soporte parcial
    <i data-lucide="square-x" style="color: red; width: 18px;"></i> = No soportado

* Hay 5 stream profiles predeterminados con la posibilidad de crear tus propios perfiles personalizados
    * ffmpeg - Dispatcharr hará proxy de streams mediante ffmpeg. No se realiza transcoding con el stream profile predeterminado de ffmpeg, solo remux de streams. Usa más recursos del sistema que proxy
    * Proxy - Hace proxy de los streams originales, lo que permite usar funciones de Dispatcharr (streams redundantes por canal) y agrega un pequeño buffer para ayudar con la estabilidad del stream. Usa menos recursos del sistema que ffmpeg.

        !!! note "Nota"
            Proxy vuelve al stream profile predeterminado de ffmpeg si el stream fuente no es mpegts

    * Redirect - Redirige la URL original del stream M3U a tu cliente. No hay proxying con este profile
    * streamlink - Para streams personalizados basados en los servicios soportados por [streamlink](https://streamlink.github.io/)
    * VLC - Dispatcharr hará proxy de streams mediante VLC. No se realiza transcoding con el stream profile predeterminado de VLC, solo remux de streams. Usa más recursos del sistema que proxy
* Custom Stream Profiles - crea tu propio stream profile personalizado haciendo clic en el botón "Add Stream Profile" en la página Settings
    * Name - un nombre para tu stream profile
    * Command - FFmpeg, Streamlink, VLC, yt-dlp, or Custom
    * Custom Command (only for Custom) - Ingresa el nombre del ejecutable (por ejemplo, ffmpeg) o la ruta completa (por ejemplo, /usr/local/bin/mycmd)
    * Parameters - Define tus parámetros personalizados de [FFmpeg](https://ffmpeg.org/ffmpeg.html), [Streamlink](https://streamlink.github.io/cli.html), [VLC](https://wiki.videolan.org/VLC_command-line_help/), o [yt-dlp](https://github.com/yt-dlp/yt-dlp?tab=readme-ov-file#output-template)
        * Los parámetros de línea de comandos admiten `{channelName}`, `{tvgId}`, `{streamUrl}`, `{userAgent}` y `{channelId}`.
    * User-Agent - Define el user-agent predeterminado para este stream profile

#### Diagrama de perfiles de stream { #visual-of-stream-profiles }
```mermaid
flowchart LR
 subgraph D["Dispatcharr"]
        SP[/"Stream Profile <br> V: HEVC, A: AC3"/]
  end
    PR["`**Provider source stream** <br> V: H264, A: EAC3`"] --> SP
    SP --> CTI(("📺<br/>Tivimate"))
```

### Perfiles de salida { #output-profiles }
Los output profiles toman la salida del stream profile y transcodifican para cualquier cliente que solicite un output profile. Permiten ajustar la salida del stream mediante URL HDHR, URL M3U y/o por usuario XC. Se ejecuta un proceso de transcode por cada par activo (channel, profile) y todos los clientes solicitantes comparten el buffer de salida resultante.

A diferencia de los stream profiles, los output profiles deben usar `pipe:0` como entrada y `pipe:1` como salida en los parámetros de ffmpeg. La salida debe estar en formato MPEG-TS (-f mpegts).

#### Diagrama de perfiles de salida <span id="visual-output-profiles"></span> [<i data-lucide="link" style="color: Grey; width: 18px;"></i>](#visual-output-profiles)
```mermaid
flowchart TB
 subgraph D["Dispatcharr"]
        SP[/"Stream Profile <br> V: H264, A: AC3"/]
        OU{"Output profile 1 <br> V: HEVC, A: AC3"}
        OU2{"Output profile 2 <br> V: H264, A: AAC"}
  end
    SP --> OU & OU2 & CTI(("📺<br/>Tivimate"))
    OU -- "HDHR-URL/output_profile/1" --> CPL(("Plex"))
    OU -- "M3U-URL?output_profile=1" --> CJE(("Jellyfin"))
    OU2 -- Dispatcharr XC User --> CDW(("🖥️<br/>Dispatcharr Web Player"))
    PR["`**Provider source stream** <br> V: H264, A: EAC3`"] --> SP
```

!!! note "Caso de uso común"
    Un profile que convierte audio AC3 a AAC para clientes de navegador y móviles, mientras el stream nativo (AC3 intacto) sigue sirviendo a Plex/Emby/Jellyfin.

!!! example "Ejemplo"
    `-i pipe:0 -c:v libx264 -b:v 2000k -vf scale=-2:720 -c:a copy -f mpegts pipe:1`

### Configuración del DVR { #dvr-settings }
<span id="dvr"></span>
* Enable Comskip (remove commercials after recording) - Activa o desactiva
* Custom comskip.ini path - Ingresa una ruta personalizada o déjala en blanco para usar los valores integrados predeterminados.
* Select comskip.ini - Haz clic en este botón para seleccionar, subir y usar un comskip.ini personalizado en Dispatcharr
* DVR Output Profile - Perfil de salida aplicado al grabar. Déjalo sin configurar para grabar el stream original.
* Start early (minutes) - Comienza la grabación esta cantidad de minutos antes del inicio programado.
* End late (minutes) - Continúa la grabación esta cantidad de minutos después del final programado.
* TV Path Template - Soporta `{show}`, `{season}`, `{episode}`, `{sub_title}`, `{channel}`, `{year}`, `{start}`, `{end}`. Usa especificadores de formato como `{season:02d}`. Las rutas relativas están bajo el directorio de tu biblioteca.
* TV Fallback Template - Template usado cuando un episodio no tiene temporada/episodio. Soporta `{show}`, `{start}`, `{end}`, `{channel}`, `{year}`.
* Movie Path Template - Soporta `{title}`, `{year}`, `{channel}`, `{start}`, `{end}`. Las rutas relativas están bajo el directorio de tu biblioteca.
* Movie Fallback Template - Template usado cuando los metadatos de película están incompletos. Soporta `{start}`, `{end}`, `{channel}`.

!!! note "Nota"
    <span id="recording-location"></span>[<i data-lucide="link" style="color: Grey; width: 18px;"></i>](#recording-location) Las grabaciones se guardan en la carpeta `/data/recordings` según tu configuración de templates. Es posible que quieras usar bind mounts de docker compose para guardar grabaciones en una ubicación diferente en tu host

    !!! example "Ejemplo"
        ```yaml
        volumes:
          - dispatcharr_data:/data
          - host_path/media:/data/recordings
        ```

### Configuración de EPG { #epg-settings }
* Minimum guide history (days) - Días mínimos de programas ya terminados que conserva cada canal. Con 0 se descartan, salvo que el canal tenga más días de catch-up.
* Maximum guide history (days) - Límite absoluto de días de programas terminados que se conservan y que puede solicitar un cliente EPG.
* Default days back - Días pasados incluidos cuando el cliente no los solicita y el usuario no configuró Days back. Con 0 no se incluyen programas anteriores. No puede exceder el máximo.
* Default days forward - Días futuros incluidos cuando el cliente no los solicita y el usuario no configuró Days forward. Con 0 se incluyen todos los programas futuros guardados.

### User-Agents
En el contexto de IPTV, un user agent es una cadena de texto que identifica la aplicación cliente (por ejemplo, un reproductor como Kodi o VLC) ante el servidor IPTV. Se incluye en los headers HTTP de las solicitudes enviadas por el cliente al servidor, informando al servidor sobre el tipo de dispositivo y software usado para acceder al stream IPTV. Dispatcharr incluye User-Agents predeterminados para VLC, Chrome y TiviMate.

* Agrega tu propio User-Agent haciendo clic en el botón "<i data-lucide="square-plus" style="color: White; width: 18px;"></i> Add User-Agent" en la página Settings
    * Name - un nombre para tu user-agent
    * User-Agent - El texto que se incluirá para tu cadena user-agent
    * Description - (Opcional) una descripción del user-agent para tu propio uso

### Acceso de red { #network-access }
Permite restringir el acceso a Dispatcharr por rango CIDR. Puedes ingresar varios rangos CIDR separados por comas. 0.0.0.0/0 permite todas las IPs
!!! example "Ejemplo"
    | CIDR Range     | Number of IPs | Range example                 |
    | -------------- | :-----------: | ----------------------------- |
    | 192.168.1.0/32 | 1             | 192.168.1.0 (single IP)       |
    | 192.168.1.0/24 | 256           | 192.168.1.0 - 192.168.1.255   |
    | 192.168.1.0/16 | 65,536        | 192.168.0.0 - 192.168.255.255 |

* M3U / EPG Endpoints - Limita el acceso a URLs M3U, EPG y HDHR (la configuración predeterminada permite acceso solo en redes locales)
* Stream Endpoints - Limita el acceso de red a URLs de stream, incluidas URLs de stream XC
* XC API - Limita el acceso a la XC API
* UI - Limita el acceso a la UI de Dispatcharr

!!! tip "Consejo"
    Para bloquear por completo el acceso a cualquiera de los anteriores, usa la dirección `127.0.0.1/32` (¡NO usar para UI!)

### Configuración del sistema { #system-settings }
* Maximum System Events - Configura cuántos eventos del sistema (channel start/stop, buffering, etc.) conservar en la base de datos (mínimo: 10, máximo: 1000). Los eventos se muestran en la página Stats.
* Persist Logs to File - Guarda los registros en disco en `/data/logs` para consultarlos desde Logs.
* Maximum Log File Size (MB) - Tamaño máximo de cada archivo de registro. Si se supera, el archivo rota.
* Log Files Kept - Número de archivos de registro que se conservan antes de eliminar el más antiguo.
* Preferred Region - Define tu región preferida
* Auto Import Mapped Files - Activa/desactiva la importación automática de archivos M3U o datos EPG xml desde /data/epgs y/o /data/m3us
* Enable IP Lookup - Consulta y muestra la IP pública y la bandera del país de la instancia en la barra lateral.
* Enable Catchup - Si lo desactivas, se bloquean los endpoints de timeshift y catch-up para todos los usuarios y los clientes dejan de recibir el anuncio de esa función. La interfaz web sigue mostrando qué canales la admiten.

### Autenticación por proxy inverso { #reverse-proxy-auth }
Habilita Reverse Proxy Auth para intercambiar un encabezado de identidad configurado (como `X-Forwarded-User`, `X-Auth-Request-User` o `Cf-Access-Authenticated-User-Email`) por tokens JWT estándar.

* La opción sigue deshabilitada hasta que indiques el proxy en `DISPATCHARR_TRUSTED_PROXIES`.
* El proxy debe eliminar los encabezados de identidad que envíen los clientes antes de reenviar las solicitudes.

### Límites de usuario { #user-limits }
* Terminate on Limit Exceeded - Marca para habilitar límites de streams de usuario según los criterios siguientes
* Prioritize Single Client Channels - prefiere liberar streams en canales que solo ese usuario está viendo
* Ignore Same-Channel Connections - cuenta varias conexiones al mismo canal live como un solo stream para el límite
* Terminate Oldest - Marca para priorizar terminar el stream más antiguo cuando se exceden los límites. Si no está marcado, prioriza el más nuevo

### Seguridad de las conexiones { #connection-security }
Muestra el estado actual de cifrado TLS para conexiones Redis y PostgreSQL. Esta sección solo es visible en [modo de despliegue modular](installation.md#modular-deployment).

* **Encryption** - Si TLS está habilitado para la conexión
* **Server Verification** (Redis) / **Verification Mode** (PostgreSQL) - Si la identidad del servidor se verifica usando un certificado de CA
* **Mutual TLS** - Si Dispatcharr se autentica ante el servidor usando un certificado de cliente

!!! note "Nota"
    Connection Security es de solo lectura. TLS se configura mediante variables de entorno en el archivo docker compose. Consulta [Seguridad de las conexiones](connection-security.md) en la sección Avanzado para conocer los detalles de configuración.

### Respaldo y restauración { #backup-restore }
Crea, programa y restaura copias de seguridad.

* **Schedule backups** — Habilita esta opción para programar copias de seguridad periódicas.
* **Advanced (Cron Expression)** — Define el horario de las copias de seguridad con una expresión cron.

    !!! example "Ejemplos"
        * `0 3 * * *` — Todos los días a las 3:00 AM
        * `0 2 * * 0` — Todos los domingos a las 2:00 AM
        * `0 */6 * * *` — Cada 6 horas
        * `30 14 1 * *` — Día 1 de cada mes a las 2:30 PM

* **Retention** — Cantidad de copias de seguridad que se conservan. Cuando una copia nueva supera el límite, se elimina la más antigua. Usa 0 para conservarlas todas.
