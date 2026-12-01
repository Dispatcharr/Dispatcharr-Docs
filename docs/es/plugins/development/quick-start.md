# Inicio rápido de desarrollo de plugins { #plugin-development-quick-start }

--8<-- "docs/es/plugins/development/.version.md"

Un plugin de Dispatcharr es un directorio con un manifiesto `plugin.json` y código Python que exporta una clase `Plugin`. En esta guía crearás un plugin mínimo con una acción y dos ajustes.

Consulta [Manifiesto y capacidades](capabilities-and-security.md) para conocer el manifiesto, los campos, las acciones y las capacidades.

## Crear el directorio del plugin { #create-the-plugin-directory }

En una instalación estándar con Compose, crea este directorio en el host:

```text
data/plugins/my-plugin/
```

Dispatcharr pone el directorio a disposición de la aplicación y de los workers de Celery en esta ruta:

```text
/data/plugins/my-plugin/
```

`DISPATCHARR_PLUGINS_DIR` permite cambiar el directorio de plugins que se usa durante la ejecución.

## Agregar el manifiesto { #add-the-manifest }

Crea `data/plugins/my-plugin/plugin.json`:

```json
{
  "manifest_version": 2,
  "name": "My Plugin",
  "version": "0.1.0",
  "description": "A minimal Dispatcharr plugin",
  "capabilities": [],
  "fields": [
    {
      "id": "enabled",
      "label": "Enabled",
      "type": "boolean",
      "default": true
    },
    {
      "id": "note",
      "label": "Note",
      "type": "string",
      "default": ""
    }
  ],
  "actions": [
    {
      "id": "run",
      "label": "Run"
    }
  ]
}
```

Los plugins nuevos deben declarar `manifest_version: 1` o posterior. Se recomienda usar la versión 2 o posterior porque activa las verificaciones de capacidades de Dispatcharr durante la ejecución. Este ejemplo no necesita capacidades adicionales.

??? info "¿Por qué usar un manifiesto?"
    Dispatcharr puede leer un manifiesto válido mientras el plugin está deshabilitado. Así puede mostrar metadatos, configuración, acciones y solicitudes de capacidades sin importar el código del plugin.

## Agregar el código del plugin { #add-the-plugin-code }

Crea `data/plugins/my-plugin/plugin.py`:

```python
class Plugin:
    def run(self, action: str, params: dict, context: dict):
        if action == "run":
            settings = context["settings"]
            return {
                "status": "ok",
                "enabled": settings.get("enabled", True),
            }

        return {
            "status": "error",
            "message": f"Unknown action: {action}",
        }
```

Dispatcharr carga la clase `Plugin` desde `plugin.py`. Un paquete también puede exportarla desde `__init__.py`. Si ambos archivos están presentes, Dispatcharr usa `plugin.py`.

Para que Dispatcharr detecte el plugin, el directorio debe contener `plugin.py` o `__init__.py` además del manifiesto.

El ID de acción que recibe `run()` coincide con la acción declarada en `plugin.json`. `context["settings"]` contiene los valores guardados de los campos del manifiesto.

Para la versión 2 del manifiesto o posterior, declara las acciones en `plugin.json`. Los campos de configuración pueden definirse en Python. Si los declaras en el manifiesto, Dispatcharr puede mostrarlos con el plugin deshabilitado. Consulta [Campos de configuración](settings-fields.md).

## Cargar y activar el plugin { #load-and-enable-the-plugin }

1. Abre **Plugins** en Dispatcharr.
2. Recarga los plugins después de crear o editar archivos locales. La lista usa un caché y no vuelve a buscar automáticamente las carpetas que copias o eliminas.
3. Abre **My Plugin**, revisa su configuración y habilítalo.
4. Ejecuta **Run** desde la página de detalle del plugin.

Los plugins nuevos están deshabilitados por defecto. Debes aprobar las capacidades que declaran antes de poder habilitarlos.

## Siguientes pasos { #next-steps }

- Define los ajustes en [Campos de configuración](settings-fields.md) y consulta las acciones y versiones en [Manifiesto y capacidades](capabilities-and-security.md).
- Consulta [Ejecución, eventos y tareas en segundo plano](runtime-and-events.md) y [Almacenamiento y ciclo de vida](storage-and-lifecycle.md) para conocer las tareas de larga duración y los datos persistentes.
- Valida y empaqueta el plugin con la guía [Probar y empaquetar un plugin](testing-and-packaging.md).
