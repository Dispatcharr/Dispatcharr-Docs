# Manifiesto y capacidades del plugin { #plugin-manifest-and-capabilities }

--8<-- "docs/es/plugins/development/.version.md"

`plugin.json` describe el plugin sin importar su código Python. Dispatcharr lo usa para mostrar metadatos, ajustes, acciones y solicitudes de capacidades mientras el plugin está deshabilitado. En los plugins habilitados, los campos no vacíos que proporciona la clase `Plugin` tienen prioridad sobre los del manifiesto.

## Estructura del manifiesto { #manifest-structure }

El manifiesto es un objeto JSON. Los plugins nuevos deben declarar `manifest_version: 1` o posterior.

```json
{
  "manifest_version": 2,
  "name": "Example Plugin",
  "version": "1.0.0",
  "description": "An example Dispatcharr plugin",
  "author": "Example Author",
  "help_url": "https://example.com/example-plugin",
  "capabilities": [],
  "fields": [],
  "actions": []
}
```

| Clave | Propósito |
| --- | --- |
| `manifest_version` | Selecciona el modelo de capacidades. |
| `name` | Nombre visible. |
| `version` | Versión del plugin. |
| `description` | Descripción breve. |
| `author` | Nombre visible del autor. |
| `help_url` | Enlace a la ayuda del plugin. |
| `capabilities` | Solicitudes de capacidades a partir de la versión 1 del manifiesto. |
| `fields` | Definiciones de la interfaz de configuración. |
| `actions` | Acciones que pueden ejecutar los usuarios o los eventos. |

Dispatcharr ignora las demás claves de nivel superior. `fields`, `actions` y `capabilities` deben ser listas JSON. Las entradas inválidas se descartan. Si `plugin.json` falta, es ilegible o está mal formado, o si el valor raíz no es un objeto, Dispatcharr trata el plugin como heredado. Un manifiesto válido que omite `manifest_version` se considera de versión 0.

## Versiones del manifiesto { #manifest-versions }

Las capacidades declaran el acceso que necesita un plugin. Dispatcharr muestra las capacidades nuevas antes de habilitar el plugin o aceptar una actualización de un plugin administrado.

Agrega las capacidades a un manifiesto de versión 1 o posterior:

```json
{
  "manifest_version": 2,
  "capabilities": [
    "outbound_network",
    "filesystem_write"
  ]
}
```

Declara solo las capacidades que necesita tu plugin. Cada declaración informa al administrador y, a partir de la versión 2 del manifiesto, habilita las comprobaciones de ejecución compatibles.

## Aprobación de capacidades { #capability-acknowledgement }

Para habilitar un plugin con capacidades efectivas nuevas, un administrador debe aprobarlas desde Dispatcharr. Si una actualización de un plugin administrado agrega capacidades, también requiere aprobación.

La aprobación es un paso administrativo. Las comprobaciones de ejecución a partir de la versión 2 usan las capacidades declaradas por el plugin y funcionan de forma independiente del registro de aprobación.

Una acción con `"async": true` solicita `background_tasks` automáticamente, aunque la capacidad no figure en la lista.

## Capacidades disponibles { #available-capabilities }

| Capacidad | Disponible desde | Eliminada en | Declárala para | Ejemplo |
| --- | --- | --- | --- | --- |
| `background_tasks` | v1 |  | Poner trabajo del plugin en cola. | Iniciar un escaneo prolongado después de devolver el control al usuario.<br>`context["dispatch_task"]("scan", {})` |
| `persistent_service` | v1 |  | Ejecutar un servicio persistente con elección de líder. | Iniciar un servicio administrado por Dispatcharr para el líder elegido.<br>`context["start_service"](self._run_service)` |
| `network_listener` | v1 |  | Asociar un socket a una dirección o escuchar conexiones. | Recibir solicitudes de webhook en un puerto local.<br>`socket.bind(("0.0.0.0", 9000))` |
| `subprocess` | v1 |  | Iniciar un subproceso. | Ejecutar una herramienta de línea de comandos que viene con el plugin.<br>`subprocess.run(["tool", "--sync"])` |
| `outbound_network` | v1 |  | Hacer conexiones de red salientes. | Llamar a una API externa.<br>`requests.get("https://api.example.com")` |
| `filesystem_write` | v1 |  | Escribir fuera de los directorios de código y datos del plugin. | Exportar un informe a otro directorio montado.<br>`open("/exports/report.txt", "w")` |
| `celery_dispatch` | v1 |  | Poner en cola una tarea interna de Celery aprobada por Dispatcharr. | Actualizar una cuenta M3U mediante una tarea permitida.<br>`context["dispatch_internal_task"]("apps.m3u.tasks.refresh_single_m3u_account", [account_id])` |
| `proxy_internals` | v1 |  | Declarar el uso previsto de las funciones internas del proxy. | Actualmente no hay una API de plugins estable para esta función.<br>`# Do not rely on an internal import` |
| `user_data` | v1 |  | Declarar el acceso previsto a datos de usuarios. | Actualmente no hay una API de plugins estable para esta función.<br>`# Do not rely on this as an access grant` |
| `external_dependencies` | v1 |  | Declarar una dependencia de software o de un servicio externo. | Comprobar si está instalada una herramienta necesaria.<br>`shutil.which("ffmpeg")` |

Los nombres de capacidades desconocidas se conservan y aparecen como capacidades personalizadas. Usa una capacidad conocida siempre que describa el acceso que necesitas.

Las capacidades eliminadas aparecerán tachadas, junto con la versión en la que se eliminaron.

!!! info "Capacidades informativas"
    `proxy_internals`, `user_data` y `external_dependencies` se registran para la aprobación administrativa y los metadatos de compatibilidad. Actualmente carecen de una API estable de plugins y no instalan dependencias.

| Versión del manifiesto | Versión mínima de Dispatcharr | Versión máxima de Dispatcharr | Declaración de capacidades | Aprobación administrativa | Comprobaciones en ejecución |
| --- | --- | --- | :---: | :---: | :---: |
| v0 | Sin definir | Sin definir | <i data-lucide="square-x" style="color: red; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i> |
| v1 | 0.34.0 | Sin definir | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-x" style="color: red; width: 18px;"></i> |
| v2 y posteriores | 0.34.0 | Sin definir | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> | <i data-lucide="square-check" style="color: limegreen; width: 18px;"></i> |

La versión 0 incluye manifiestos que omiten `manifest_version`. La versión 1 lee las declaraciones y requiere aprobación administrativa antes de habilitar el plugin. Las comprobaciones en ejecución que se describen más abajo se aplican a partir de la versión 2, que se recomienda para plugins nuevos.

## Acciones { #actions }

A partir de la versión 2, declara todas las acciones ejecutables en la lista `actions` de `plugin.json`. Dispatcharr usa el manifiesto para conocer las capacidades de las acciones antes de habilitar el plugin. Las versiones 0 y 1 también admiten acciones definidas en la clase `Plugin` de Python.

Un plugin habilitado puede proporcionar los campos mediante el atributo `fields` o la función `get_fields`. Si deben verse mientras el plugin está deshabilitado, inclúyelos también en el manifiesto. Consulta [Campos de configuración](settings-fields.md).

Cada acción necesita un `id` y un `label`:

```json
{
  "id": "sync",
  "label": "Synchronize",
  "description": "Fetch the latest data.",
  "confirm": {
    "title": "Synchronize now?",
    "message": "This may take several minutes."
  }
}
```

Las acciones también pueden definir `button_label`, `button_variant`, `button_color`, `confirm`, `events` y `async`. Usa `confirm: true` para la confirmación predeterminada o proporciona un objeto con `required`, `title` y `message`. Cada acción manual se ejecuta en la cola de tareas de plugins. Una acción con `"async": true` devuelve de inmediato un ID de tarea y solicita `background_tasks`.

Las acciones pueden suscribirse a eventos de Connect mediante una lista `events`. Consulta [Ejecución, eventos y tareas en segundo plano](runtime-and-events.md) para conocer el payload y el comportamiento de las acciones.

??? example "Poner una acción del plugin en cola"
    Declara la acción en `plugin.json`, solicita `background_tasks` y ponla en cola desde otra acción:

    ```python
    task_id = context["dispatch_task"]("scan", {"full": True})
    return {"status": "started", "task_id": task_id}
    ```

## Comprobaciones disponibles durante la ejecución { #supported-runtime-checks }

A partir de la versión 2 del manifiesto, Dispatcharr comprueba estas capacidades en las operaciones compatibles:

| Capacidad | Operaciones que se comprueban |
| --- | --- |
| `background_tasks` | `context["dispatch_task"]`. |
| `persistent_service` | Hooks de liderazgo. |
| `celery_dispatch` | `context["dispatch_internal_task"]`, además de la lista de tareas internas permitidas. |
| `network_listener` | Algunas operaciones para asociar sockets y escuchar conexiones. |
| `outbound_network` | Algunas operaciones de conexión HTTP y por socket. |
| `subprocess` | Algunas funciones de `subprocess`. |
| `filesystem_write` | Escrituras fuera de los directorios de código y datos persistentes y operaciones que crean o eliminan directorios supervisados compartidos. |

`proxy_internals`, `user_data` y `external_dependencies` tienen fines informativos. Actualmente carecen de comprobaciones en ejecución y `external_dependencies` no instala dependencias.

La interfaz indica que `network_listener` requiere reiniciar. Tenlo en cuenta al planificar un plugin que escuche conexiones.

`with socket.socket() as sock:` cierra el socket al salir del bloque, incluso si ocurre una excepción. El gestor de contexto mantiene las comprobaciones de `network_listener` y `outbound_network` cuando corresponden.

## Límites de seguridad { #security-boundary }

Los plugins se ejecutan como código Python en el proceso de Dispatcharr. Las comprobaciones de capacidades ofrecen protección parcial sin aislar el proceso ni implementar un sandbox completo. El código de un plugin de confianza puede eludir las comprobaciones hechas al nivel de Python.

Instala plugins solo de fuentes de confianza. Revisa las capacidades solicitadas, el código fuente y la versión antes de habilitar el plugin. Usa el registro oficial u otro repositorio con un proceso de confianza y verificación adecuado.

Consulta [Ejecución, eventos y tareas en segundo plano](runtime-and-events.md) para conocer los patrones de ejecución.
