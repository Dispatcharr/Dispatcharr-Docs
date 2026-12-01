# Almacenamiento y ciclo de vida de los plugins { #plugin-storage-and-lifecycle }

--8<-- "docs/es/plugins/development/.version.md"

Implementa `stop(context)` para liberar recursos al deshabilitar, eliminar o recargar el plugin. Si no existe `stop()`, Dispatcharr llama a `run("stop", {}, context)` para mantener la compatibilidad.

Al deshabilitar o eliminar el plugin, `stop()` se ejecuta en una transacción de base de datos mientras la fila del plugin está bloqueada. Mantén el hook breve y deja abiertas las conexiones de base de datos. Si hay un error de base de datos, se revierten los cambios de la transacción y la deshabilitación o eliminación se completa.

Usa `context["code_dir"]` para acceder a los archivos incluidos en el plugin y trata ese directorio como de solo lectura. Usa `context["data_dir"]` para el estado modificable que debe persistir, como una base de datos local, un caché o datos descargados. Dispatcharr guarda esos datos en `/data/plugins/_data/<canonical-plugin-id>/` para que se conserven cuando una actualización reemplace el directorio de código del plugin administrado.

Los plugins administrados identifican sus datos por el slug del repositorio. Si el repositorio elimina un plugin o una importación ZIP lo reemplaza, Dispatcharr conserva esa identidad aunque el plugin deje de estar administrado. Dentro de `data_dir`, Dispatcharr reserva `_uploads` para las [cargas de los campos de archivo](settings-fields.md).

!!! info "Archivos y datos del plugin"
    Dispatcharr crea `data_dir` al preparar el contexto de una acción o de liderazgo. El directorio estable `_data/<canonical-plugin-id>/` almacena los datos modificables del plugin. Puede que aún no exista al importar el módulo o al ejecutar `Plugin.__init__`. Dispatcharr carece de un directorio genérico de recursos estáticos y de rutas HTTP para plugins. Lee los recursos incluidos desde `code_dir` y reserva `logo.png` en la raíz para el ícono del plugin.

??? example "Guardar el estado persistente del plugin"
    ```python
    from pathlib import Path

    cache_file = Path(context["data_dir"]) / "cache.json"
    cache_file.write_text('{"last_sync": "2026-10-22"}')
    ```

Para escribir fuera de los directorios de código y datos, solicita la capacidad correspondiente. Consulta [Manifiesto y capacidades](capabilities-and-security.md).

## Directorios supervisados { #watched-directories }

El contexto `dispatcharr` está disponible en `get_fields`, en las acciones, en `stop` y en los hooks de liderazgo. El diccionario `directories` proporciona las rutas supervisadas `logos` (`/data/logos`), `m3u` (`/data/m3us`) y `epg` (`/data/epgs`). Es posible que todavía no existan si nadie las ha usado.

```python
from pathlib import Path

api = context["dispatcharr"]
logos_dir = Path(api["ensure_directory"]("logos"))
snapshot = logos_dir / "my-plugin-snapshot"
# Only remove a directory after checking that its contents belong to your plugin.
if snapshot.is_dir():
    api["remove_directory"](snapshot)
```

`ensure_directory(name)` crea el directorio supervisado indicado cuando se necesita y devuelve su ruta. `remove_directory(path)` elimina un árbol mediante una ruta absoluta dentro del directorio de datos del plugin o de un directorio supervisado. Rechaza las propias raíces, las rutas externas y el acceso mediante enlaces simbólicos. Si el destino no existe, lanza `FileNotFoundError`. Antes de eliminar contenido compartido, comprueba que pertenece al plugin.

A partir de la versión 2 del manifiesto, necesitas `filesystem_write` para crear un directorio supervisado o eliminar un árbol dentro de él. Puedes eliminar árboles en el directorio de datos del propio plugin sin esa capacidad. Las versiones 0 y 1 no aplican esta verificación. Las funciones de detección dejan de ser válidas cuando termina `get_fields`. Las funciones de ejecución dejan de funcionar cuando se reemplaza o elimina la instancia cargada. Estas verificaciones carecen de aislamiento.
