
[![Interfaz de Dispatcharr](assets/dispatcharr_ui_beta.png)](getting-started.md)

<div class="grid cards" markdown>

- :material-github: [Repositorio de __GitHub__](https://github.com/Dispatcharr/Dispatcharr)
- :octicons-container-16: [Imágenes de __contenedor__ en GitHub](https://github.com/Dispatcharr/Dispatcharr/pkgs/container/dispatcharr)
- :fontawesome-regular-circle-play: [__Instalación__](installation.md)
- :material-cog: [__Configuración__](system.md)


</div>
## Descripción general { #overview }
Dispatcharr (se pronuncia como «dispatcher») es una plataforma de código abierto para administrar IPTV, EPG y VOD. Funciona como editor de listas M3U/M3U8 y proxy de streams. Desde una sola aplicación alojada en tu propio servidor puedes organizar listas complejas y ofrecerlas a Emby, Plex, Jellyfin, ChannelsDVR o cualquier otro cliente compatible.

Es el miembro de la familia \*arr dedicado a IPTV, pensado para quienes buscan una herramienta sencilla, confiable y flexible.

Con Dispatcharr puedes hacer lo siguiente.

- Recopilar, organizar y distribuir tus streams de IPTV con un número ilimitado de fuentes M3U y EPG.
- Gestionar datos de la guía electrónica de programación (EPG) desde XMLTV, Schedules Direct o guías ficticias generadas por la aplicación.
- Aplicar filtros avanzados, importar listas y retransmitir streams.
- Reproducir películas y series bajo demanda con metadatos de IMDb y TMDB.
- Grabar TV en vivo con el DVR integrado.
- Dar a tus familiares y amigos cuentas propias con acceso limitado.
- Acceder a tus streams desde una interfaz fácil de usar, en una sola aplicación alojada en tu propio servidor.

## Funciones { #features }

**Streams y proxy**

- __Motor de proxy para streams__: mejora la confiabilidad, reduce las conexiones al proveedor, comparte un stream de origen entre varios clientes y cambia automáticamente a una fuente de respaldo si el stream falla o se detecta buffering.
- __Perfiles de stream__: elige cómo se conecta Dispatcharr a los streams de origen (VLC, FFmpeg, Streamlink o un comando personalizado).
- __Perfiles de salida__: transcodifica la salida del perfil de stream antes de enviarla al cliente, por ejemplo a AC3 para servidores multimedia o a AAC para navegadores. Elige entre los contenedores fMP4 y MPEG-TS.
- __Compatible con VPN__: ejecuta Dispatcharr detrás de un contenedor VPN como Gluetun para que todo el tráfico hacia los proveedores use una sola conexión VPN y los clientes accedan a contenido restringido por región sin su propia VPN.

**Datos de contenido y guía**

- __M3U y Xtream Codes__: importa, filtra y organiza listas de varios proveedores.
- __Asignación y generación de EPG__: usa XMLTV, Schedules Direct o guías ficticias y asigna automáticamente los datos de la guía a tus canales.
- __Video bajo demanda__: explora y reproduce películas y series con metadatos detallados.
- __Catch-up y timeshift__: vuelve a ver programas recientes de proveedores Xtream Codes con archivo, con controles globales y por usuario.

**Grabación y salida**

- __DVR integrado__: programa grabaciones únicas o recurrentes desde la guía de TV, administra reglas de series, elimina anuncios con Comskip de forma opcional y mira grabaciones en curso.
- __Salida en varios formatos__: M3U, XMLTV, API de Xtream Codes y emulación de dispositivos HDHomeRun.
- __Integración con centros multimedia__: con la emulación HDHomeRun, Plex, Emby y Jellyfin detectan Dispatcharr como sintonizador de TV en vivo y pueden grabar en sus propias bibliotecas DVR. También es compatible con ChannelsDVR.

**Gestión y extensibilidad**

- __Panel de estadísticas en tiempo real__: monitorea las sesiones en vivo, VOD y catch-up, las conexiones de clientes, el ancho de banda, los eventos de buffering y el estado de los streams.
- __Acceso multiusuario__: asigna permisos por usuario para canales, perfiles y funciones y restringe el acceso por red. Comparte streams por M3U o mediante la API de Xtream Codes.
- __Sistema de plugins__: automatiza tareas, conéctate a servicios externos o agrega flujos de trabajo.
- __Alojamiento propio__: control total sin depender de servicios de terceros.

## Licencia (GNU AGPL v3.0) { #license-gnu-agpl-v30 }

Este proyecto está bajo licencia [GNU AGPL v3.0](https://www.gnu.org/licenses/agpl-3.0.html).

* Usa y modifica el software. Cualquier persona puede usarlo, estudiarlo y modificarlo.
* Comparte el código fuente. Si distribuyes el software o ejecutas una versión modificada como servicio, debes poner a disposición el código fuente correspondiente.
* Mantén el código abierto. Las obras derivadas deben conservar la misma licencia AGPL.

## Contribución { #contributing }
Aceptamos pull requests, reportes de errores y sugerencias de funciones. Te pedimos que cumplas estas pautas.

Respeta la licencia GNU AGPL v3.0.
Sigue las buenas prácticas y los estándares de código del proyecto.
Trata con respeto a todas las personas que contribuyen.

Agradecemos tus contribuciones de código y documentación, así como tus reportes de errores.
