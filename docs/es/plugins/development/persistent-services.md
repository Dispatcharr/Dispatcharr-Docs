# Servicios persistentes de plugins { #persistent-plugin-services }

--8<-- "docs/es/plugins/development/.version.md"

Evita iniciar servidores, listeners o bucles persistentes al importar un módulo o dentro de `Plugin.__init__`. Usa los hooks de liderazgo y el sistema de servicios administrados de Dispatcharr:

```python
class Plugin:
    def on_leader_acquired(self, context):
        context["start_service"](self._run_service, name="exporter")

    def _run_service(self, stop_event):
        while not stop_event.is_set():
            self._publish_metrics()
            stop_event.wait(10)

    def on_leader_lost(self, context):
        self._close_plugin_resources()
```

Declara la capacidad `persistent_service` si el plugin implementa estos hooks. Dispatcharr elige a un worker como líder del plugin y administra el liderazgo mediante un lease en Redis.

`context["start_service"](target, name=None)` inicia un hilo nativo administrado por Dispatcharr para el líder. La función recibe un `threading.Event` llamado `stop_event`. Comprueba el evento regularmente o espera a que se active y, cuando se active, libera cuanto antes los sockets y demás recursos externos.

Dispatcharr activa el evento de detención y espera brevemente a que termine el hilo cuando se pierde el liderazgo, se deshabilita o recarga el plugin, falla el inicio o se detiene el worker. `start_service` solo está disponible en los hooks de liderazgo. Evita usar `gevent.spawn`, `gevent.spawn_later` o crear un `threading.Thread` para tareas persistentes del plugin.

El contexto de liderazgo proporciona `settings`, `code_dir`, `data_dir`, `logger`, acciones, funciones para poner tareas en cola y `start_service`. `settings` es una copia de la configuración al detectar el plugin. Usa `context["get_settings"]()` para consultar los ajustes actuales y sus valores predeterminados. Lee la base de datos y puede fallar si se eliminó el plugin.

El servicio líder puede poner una acción declarada en cola como ejecución programada:

```python
task_id = context["dispatch_scheduled_task"]("sync", {"full": True})
```

La programación requiere `background_tasks` y verifica que el proceso local siga siendo líder. Durante un cambio de liderazgo puede haber ejecuciones simultáneas. Las tareas que ya están en cola continúan aunque se pierda el liderazgo.

Si el servicio termina de forma inesperada o lanza una excepción, Dispatcharr libera el liderazgo y demora los intentos de recuperarlo en el proceso local. Otro worker puede asumirlo antes. Los administradores pueden consultar el estado del lease y el número de fallas en `GET /api/plugins/plugins/<key>/service-health/`. `unknown` indica que no hay un registro de estado vigente.

El liderazgo puede cambiar durante un reinicio de workers o una falla de Redis. Los hooks deben ser idempotentes, permitir que otro líder asuma el servicio y tolerar un solapamiento breve entre líderes.

Si el cliente de Redis no está disponible, el mecanismo alternativo puede elegir un líder en cada proceso. Si falla un comando de Redis, falla la adquisición o renovación del lease. Diseña los servicios para tolerar líderes simultáneos y liberar recursos externos rápidamente.

Consulta [Manifiesto y capacidades](capabilities-and-security.md) para conocer las capacidades requeridas.
