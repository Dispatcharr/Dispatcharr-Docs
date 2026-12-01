# API e integración de plugins { #plugin-apis-and-integration }

--8<-- "docs/es/plugins/development/.version.md"

Los plugins se ejecutan dentro de la aplicación Django de Dispatcharr. Usa `context["dispatch_task"]` para las acciones del propio plugin y `context["report_progress"]` para informar el progreso. Los plugins pueden usar los modelos y las transacciones de Django cuando corresponda. Evita pedir la URL o las credenciales de Dispatcharr para llamar a la propia aplicación. Usa `context["logger"]` para registrar eventos y evita guardar credenciales o datos sensibles.

Elige la integración más específica para cada tarea.

1. Para ejecutar otra acción de tu plugin, declárala y usa `dispatch_task`. Consulta [Ejecución y eventos](runtime-and-events.md#long-running-work).
2. Para solicitar una tarea de Dispatcharr aprobada que se ejecuta en segundo plano, usa `dispatch_internal_task` como se muestra más abajo.
3. Si necesitas acceso a datos mediante Django, usa los modelos y transacciones de la aplicación. Estas interfaces internas pueden cambiar. Prueba con las versiones de Dispatcharr que admite tu plugin.

Si necesitas HTTP, usa `reverse()` de Django para generar URLs internas, establece un tiempo de espera breve y declara `outbound_network` a partir de la versión 2 del manifiesto.

Dispatcharr se encarga de la limpieza de las operaciones normales del ORM en `run()` y `stop()`. Los hilos o greenlets iniciados por el plugin deben cerrar sus propias conexiones de base de datos al finalizar. Deriva el trabajo costoso a la cola en segundo plano cuando corresponda y mantén ligeros los hooks del ciclo de vida.

## Tareas internas aprobadas { #approved-internal-tasks }

`context["dispatch_internal_task"]` solo acepta tareas de Dispatcharr aprobadas de forma explícita. A partir de la versión 2 del manifiesto debes declarar `celery_dispatch`. Solo las tareas aprobadas se envían a la cola `plugins`.

Para poner una actualización de EPG en cola, por ejemplo, agrega `"celery_dispatch"` a la lista `capabilities` del manifiesto. Después llama a la función desde una acción con el ID de la fuente EPG que quieres actualizar:

```python
task_id = context["dispatch_internal_task"](
    "apps.epg.tasks.refresh_epg_data", args=[source_id]
)
return {"status": "started", "task_id": task_id}
```

Las tareas aprobadas son `apps.epg.tasks.refresh_epg_data` y `apps.m3u.tasks.refresh_single_m3u_account`. Consulta [Ejecución y eventos](runtime-and-events.md) para las acciones del plugin.

Habilita el plugin, aprueba la capacidad solicitada y ejecuta la acción con un ID de fuente válido. El ID de tarea devuelto permite identificar el trabajo en cola. La actualización puede seguir pendiente.

## Endpoints REST { #rest-endpoints }

Estos endpoints sirven para integrar interfaces y herramientas. Desde el propio proceso del plugin, usa las funciones del contexto.

Después de copiar un directorio de plugin, por ejemplo, llama al endpoint de recarga antes de listar los plugins. Para ejecutar una acción, primero habilita el plugin y luego envía el ID y los parámetros al endpoint de ejecución. Autentica las solicitudes según la configuración de tu instancia de Dispatcharr.

| Método y ruta | Propósito |
| --- | --- |
| `GET /api/plugins/plugins/` | Listar plugins. |
| `POST /api/plugins/plugins/reload/` | Volver a detectar plugins. |
| `POST /api/plugins/plugins/import/` | Importar un ZIP en el campo multipart `file`. |
| `POST /api/plugins/plugins/<key>/settings/` | Actualizar la configuración con `{"settings": {...}}`. |
| `POST /api/plugins/plugins/<key>/run/` | Ejecutar una acción con `{"action": "id", "params": {...}}`. |
| `POST /api/plugins/plugins/<key>/enabled/` | Habilitar o deshabilitar con `{"enabled": true}` o `false`. |
| `DELETE /api/plugins/plugins/<key>/delete/` | Desinstalar un plugin. |

Ejecutar una acción de un plugin deshabilitado devuelve HTTP 403. Al desinstalar un plugin con datos guardados, una solicitud sin elegir qué hacer con los datos devuelve HTTP 409 y `data_confirmation_required: true`. Vuelve a intentarlo con un cuerpo JSON que contenga `{"data_action": "keep"}` o `{"data_action": "delete"}`. Los directorios de datos vacíos se eliminan automáticamente.
