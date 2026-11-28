# Ejecución, eventos y tareas en segundo plano { #runtime-events-and-background-work }

--8<-- "docs/es/plugins/development/.version.md"

Dispatcharr ejecuta las acciones de plugins mediante la cola `plugins` de Celery. El plugin procesa cada acción mediante su clase `Plugin`:

```python
class Plugin:
    def run(self, action: str, params: dict, context: dict):
        if action == "sync":
            return {"status": "ok"}

        return {"status": "error", "message": f"Unknown action: {action}"}
```

El valor de `action` es el ID declarado en `plugin.json`. `params` contiene los valores que envía quien llama a la acción. `context` proporciona la configuración del plugin, el logger y los directorios de código y datos.

## Tareas de larga duración { #long-running-work }

Las acciones manuales se ejecutan en la cola `plugins`. Normalmente, una acción espera el resultado del worker. Marca una acción con `"async": true` para devolver el control de inmediato y ejecutarla en segundo plano.

Los workers estándar consumen las colas `celery` y `plugins`. Los workers con configuración personalizada deben consumir `plugins` para que las acciones no queden en cola. `CELERY_MIN_WORKERS` y `CELERY_MAX_WORKERS` configuran la concurrencia del worker compartido al iniciar.

Un plugin también puede poner en cola una de sus acciones declaradas:

```python
task_id = context["dispatch_task"]("do_scan", params)
return {"status": "started", "task_id": task_id}
```

`dispatch_task` solo acepta IDs de acciones declaradas en el manifiesto. A partir de la versión 2 requiere `background_tasks`. Una acción marcada con `"async": true` solicita esa capacidad automáticamente.

Las tareas en segundo plano pueden informar su progreso:

```python
context["report_progress"](50, "Scanning streams")
```

El progreso está disponible mientras se ejecuta una tarea de plugin. Dispatcharr registra el historial y envía actualizaciones a la interfaz. Informar el progreso fuera de una tarea activa no tiene efecto.

Las acciones en cola pueden indicar el resultado en el diccionario que devuelven. Devuelve `{"status": "ok"}` en caso de éxito, `{"status": "error", "message": "..."}` para marcar la tarea como fallida o `{"status": "partial", "message": "..."}` para registrar una advertencia sin marcar como fallida la tarea de Celery. Todos los resultados, incluidos los errores que devuelve el plugin, se guardan en el historial de tareas en segundo plano según los límites de retención. Una tarea completada con resultado no nulo serializable como JSON permite descargarlo. Una excepción que no devuelva un resultado carece de archivo de salida.

Los resultados deben ser serializables como JSON y contener solo números finitos. Un resultado no válido hace fallar la tarea y se descarta. Si se espera una acción y esta devuelve `status: error`, la API responde con HTTP 500 e incluye el diccionario en `result`, junto a `success: false` y `error`.

El historial identifica el tipo de activación como `manual`, `action`, `schedule` o `event`. Los registros antiguos pueden indicar `unknown`. Los administradores pueden filtrar por tipo si el historial contiene más de uno. Usa `PLUGIN_TASK_HISTORY_MAX_ENTRIES` para guardar entre 1 y 5000 entradas por plugin o `PLUGIN_TASK_HISTORY_TTL_SECONDS` para conservarlas entre 1 segundo y 90 días. Los valores predeterminados son 50 entradas y 7 días.

### Proporcionar datos de diagnóstico { #provide-diagnostic-output }

Para una acción en segundo plano, devuelve un diccionario serializable como JSON con detalles que ayuden al administrador a investigar la ejecución. Por ejemplo, una acción de escaneo podría devolver:

```python
return {
    "status": "partial",
    "message": "Some sources could not be scanned",
    "plugin_version": "1.2.3",
    "diagnostics": {
        "sources_checked": 12,
        "sources_failed": 2,
        "failure_codes": ["timeout", "invalid_response"],
    },
}
```

En tu propio plugin, usa la versión real de la publicación. Cuando termine la acción, el administrador puede abrir **Tasks**, seleccionar **View history** y usar **Download output** para guardar el resultado completo como JSON. Incluye resúmenes y códigos de diagnóstico cuando sean útiles y evita incluir contraseñas, tokens de API, URLs privadas, datos personales u otros secretos. Revisa la salida antes de compartirla con soporte. El historial se conserva según los límites configurados.

### Actualizar después de una acción { #refresh-after-an-action }

Una acción puede solicitar una actualización en el diccionario que devuelve:

```python
return {
    "status": "ok",
    "message": "Updated",
    "_dispatcharr": {"refresh": "plugin"},
}
```

Usa `"ui"` para obtener los metadatos y ajustes actuales sin recalcular los valores de `get_fields`. Usa `"plugin"` para recargar el plugin en el worker al terminar la acción, regenerar sus campos y actualizar los clientes conectados. El backend recarga aunque el navegador se desconecte. Los demás workers detectan la recarga la próxima vez que buscan plugins.

Las actualizaciones conservan los ajustes individuales sin guardar por encima de los valores recién obtenidos. Si el usuario y el servidor cambiaron el mismo ajuste, la edición local prevalece hasta que se guarde o descarte.

Las directivas se aplican a resultados correctos o parciales, incluidas las acciones en segundo plano. Los resultados de error se omiten. Al recargar un plugin, se espera a que finalicen las acciones activas y otras recargas explícitas en los workers que comparten su directorio. Las acciones en cola aún no cuentan como activas. La recarga ejecuta los hooks de detención y afecta a los servicios persistentes. Si la recarga solicitada falla, la tarea devuelve un error aunque la acción ya se haya ejecutado.

## Acciones activadas por eventos { #event-actions }

Las acciones pueden suscribirse a eventos de Connect:

```json
{
  "id": "on_channel_start",
  "label": "Handle channel start",
  "events": ["channel_start"]
}
```

Cuando Dispatcharr recibe un evento coincidente, pone la acción en cola sin esperar el resultado. La entrega de eventos es independiente del ajuste `async` de la acción.

La acción recibe estos datos:

```python
params = {
    "event": event_name,
    "payload": payload,
}
```

Los campos del payload dependen del evento. Algunos incluyen datos del stream, del canal, del proveedor o del perfil. El plugin debe tolerar la ausencia de campos.

## Tareas programadas del plugin { #plugin-owned-scheduled-tasks }

Un plugin puede importar desde su punto de entrada módulos con tareas de Celery `@shared_task`. Si el plugin está habilitado, Dispatcharr registra esas tareas como propias del plugin.

Al deshabilitar el plugin, Dispatcharr suspende sus tareas periódicas habilitadas. Al volver a habilitarlo, restaura las tareas que suspendió y que aún existen. Si eliminas el plugin, elimina sus registros de tareas periódicas y conserva las definiciones de intervalos y crontab compartidas.

??? info "Asociación de tareas programadas al plugin"
    Dispatcharr asocia al plugin solo las tareas importadas mientras está habilitado. Para que Dispatcharr administre una tarea programada, el plugin debe haberse cargado correctamente.

Consulta [Almacenamiento y ciclo de vida](storage-and-lifecycle.md) para datos persistentes y [Servicios persistentes](persistent-services.md) para servicios administrados por un líder. Revisa [Manifiesto y capacidades](capabilities-and-security.md) antes de usar operaciones privilegiadas.
