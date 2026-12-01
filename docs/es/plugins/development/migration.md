# Migrar un plugin existente { #migrate-an-existing-plugin }

--8<-- "docs/es/plugins/development/.version.md"

Los plugins sin `manifest_version` usan la versión 0. Las versiones 1 y 2 del manifiesto requieren Dispatcharr 0.34.0 o posterior. Consulta [Manifiesto y capacidades](capabilities-and-security.md) para conocer las versiones y capacidades.

Antes de cambiar el manifiesto, prueba una copia del plugin en una instancia compatible de Dispatcharr. Registra la configuración actual y haz una copia de seguridad de los archivos modificables para comprobar que la actualización conserva los datos que necesitan los usuarios.

## Migrar de la versión 0 a la 1 { #move-from-version-0-to-1 }

Agrega `manifest_version: 1` a `plugin.json` y declara las capacidades que necesita el plugin. Los administradores deben aprobar las capacidades solicitadas antes de habilitarlo. La versión 1 admite otros tipos y atributos de campos. Consulta [Campos de configuración](settings-fields.md).

Por ejemplo, para un plugin que llama a una API externa:

```json
{
  "manifest_version": 1,
  "capabilities": ["outbound_network"]
}
```

Agrega estas claves al manifiesto existente y conserva su nombre, campos y acciones. Incluye todas las capacidades necesarias, recarga el plugin y comprueba el aviso de aprobación y los ajustes antes de continuar.

## Preparar la migración a la versión 2 { #prepare-for-version-2 }

1. Mueve el estado modificable desde el directorio de código reemplazable a `context["data_dir"]`. Consulta [Almacenamiento y ciclo de vida](storage-and-lifecycle.md).
2. Mueve las tareas persistentes que se iniciaban al importar el módulo o en `Plugin.__init__` a servicios administrados por el worker líder. Declara `persistent_service` y las demás capacidades necesarias.
3. Usa `dispatch_task` para las acciones del plugin y reserva `dispatch_internal_task` para tareas de Dispatcharr aprobadas. Declara las capacidades correspondientes.
4. Revisa los accesos a la red, a los subprocesos y al sistema de archivos. Declara las capacidades apropiadas, establece `manifest_version` en 2 y prueba el plugin con esas declaraciones.
5. Prueba la habilitación, las actualizaciones, las acciones, la recarga, la deshabilitación y el traspaso del servicio. Un administrador debe aprobar cualquier capacidad nueva que se solicite al actualizar.

Por ejemplo, una acción que escribía `cache.json` junto a `plugin.py` puede usar la ruta persistente que proporciona Dispatcharr:

```python
from pathlib import Path

def run(self, action, params, context):
    cache_file = Path(context["data_dir"]) / "cache.json"
    cache_file.write_text("{}", encoding="utf-8")
    return {"status": "ok"}
```

Antes de publicar la actualización, planifica cómo copiarás los datos existentes a la ubicación nueva. Prueba una actualización con datos reales. Recarga y reinicia para confirmar que el plugin lee esos datos desde el directorio persistente. Por último, cambia el manifiesto a la versión 2 y repite las pruebas de acciones y del ciclo de vida.

Las verificaciones de la versión 2 ofrecen protección parcial y carecen de aislamiento. Los plugins siguen ejecutando código Python de confianza dentro de Dispatcharr.
