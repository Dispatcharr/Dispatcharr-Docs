# Campos de configuración de plugins { #plugin-settings-fields }

--8<-- "docs/es/plugins/development/.version.md"

Los campos de configuración permiten que un administrador ajuste un plugin sin editar su código. Agrega las definiciones a la lista `fields` de `plugin.json` y lee sus valores desde `context["settings"]` en una acción. Si aún no creaste un plugin, comienza por la [guía de inicio rápido](quick-start.md).

Cada campo necesita un `id` y un `type`. Usa `label` para los campos visibles. Por ejemplo, agrega este objeto a la lista `fields` del manifiesto:

Los tipos y atributos disponibles dependen de `manifest_version`, tanto si defines los campos en `plugin.json` como si usas el atributo `fields` de la clase o `get_fields`. Establece `manifest_version` en `plugin.json` incluso si defines los campos en Python. Las versiones de esta página se refieren al manifiesto.

Dispatcharr registra una advertencia e ignora los tipos de campo incompatibles. Elimina los atributos no admitidos y conserva el resto del campo. Detectar los campos no borra la configuración guardada. Si al menos un campo tiene ID, al guardar se ignoran las claves desconocidas enviadas y se conservan los valores existentes que no coinciden con ningún ID de campo. Si no hay IDs de campo, se reemplaza toda la configuración guardada con los datos que se enviaron. Configura la versión correcta del manifiesto antes de guardar.

```json
{
  "id": "api_url",
  "label": "API URL",
  "type": "string",
  "default": "",
  "placeholder": "https://api.example.com",
  "help_text": "The service endpoint."
}
```

En `run`, lee el valor guardado con `context["settings"].get("api_url", "")`. Recarga el plugin después de cambiar el manifiesto. Luego abre su configuración, ingresa un valor y guárdalo antes de ejecutar la acción.

| Tipo | Disponible desde | Eliminado en | Uso |
| --- | --- | --- | --- |
| `string` | v0 |  | Campo de texto corto. |
| `text` | v0 |  | Campo de texto de varias líneas. |
| `number` | v0 |  | Campo numérico. |
| `boolean` | v0 |  | Opción de activación o desactivación. |
| `select` | v0 |  | Un valor de `options`. |
| `multiselect` | v1 |  | Varios valores de `options`. |
| `info` | v0 |  | Información de solo lectura. |
| `section` | v1 |  | Sección visual de configuración. |
| `table` | v1 |  | Lista de filas estructuradas. |
| `file` | v1 |  | Archivo subido desde la interfaz de configuración del plugin. |

Estos atributos tienen requisitos adicionales de versión del manifiesto:

| Atributo | Se aplica a | Disponible desde | Eliminado en |
| --- | --- | --- | --- |
| `section` | Todos los tipos de campo | v1 |  |
| `collapsed` | `section` | v1 |  |
| `columns` | `table` | v1 |  |
| `accept`, `max_size` | `file` | v1 |  |
| `rows` | `text` | v1 |  |

Los campos también pueden usar `default`, `description`, `placeholder`, `input_type`, `rows`, `min`, `max`, `step`, `value`, `options`, `section` y `collapsed` según corresponda. `rows` establece la altura visible inicial de un campo `text` y debe ser un entero positivo. El valor predeterminado es 4. Para `select` y `multiselect`, define las opciones en `options`. Una tabla almacena una lista de objetos, uno por fila. Define cada columna en `columns` mediante `id`, `type` y, normalmente, `label`. Las columnas admiten `string`, `number`, `boolean` y `select`. Los administradores pueden restablecer los valores predeterminados declarados.

Las opciones de `select` y `multiselect` son objetos como `{"value": "safe", "label": "Safe"}`. La selección múltiple guarda una lista de valores. Las columnas de selección usan el mismo formato. El orden de las filas se conserva. Al guardar se rechazan los valores de celda no válidos. Las claves guardadas que ya no corresponden a columnas se ignoran y se conservan.

Por ejemplo, agrega este campo a `fields` en el manifiesto para permitir que el administrador elija un modo:

```json
{
  "id": "mode",
  "label": "Mode",
  "type": "select",
  "default": "safe",
  "options": [
    {"value": "safe", "label": "Safe"},
    {"value": "fast", "label": "Fast"}
  ]
}
```

Lee el valor seleccionado con `context["settings"].get("mode", "safe")`. Para la selección múltiple, usa `multiselect`, establece un valor predeterminado de lista como `[]` y declara la versión 1 del manifiesto o posterior.

Los marcadores de sección solo organizan visualmente los campos. Si su `section` no coincide con una sección declarada, el campo se muestra sin agrupar. El estado expandido o contraído se trata como una preferencia de la interfaz y se guarda aparte de los ajustes.

Los campos de archivo pueden especificar `accept` y `max_size`. Los archivos se escriben en `_uploads/<field-id>/` dentro del `data_dir` persistente del plugin. Dispatcharr solo guarda la ruta resultante en la configuración. El directorio `_uploads` está reservado para los archivos administrados por Dispatcharr. El servidor limita las extensiones, aplica un tope de tamaño e impide que los archivos cargados reemplacen el código del plugin. Valida el contenido de los archivos antes de usarlo.

El navegador usa `accept` para orientar la selección de archivos. El servidor aplica su propia lista de extensiones permitidas. Al subir otro archivo al mismo campo, se reemplaza el anterior. Los archivos se conservan al actualizar el plugin y, al desinstalarlo, se aplica la decisión de conservar o eliminar los datos. Los archivos antiguos guardados en el directorio de código no se migran automáticamente. Es posible que debas subirlos de nuevo.

??? example "Agrupar campos y guardar filas estructuradas"
    Usa un campo `section` para agrupar ajustes relacionados. Un campo `table` guarda una lista de objetos de fila con columnas de tipo `string`, `number`, `boolean` o `select`.

    ```json
    {
      "manifest_version": 1,
      "fields": [
        {"id": "advanced", "label": "Advanced", "type": "section", "collapsed": true},
        {"id": "rules", "label": "Rules", "type": "table", "section": "advanced", "default": [], "columns": [{"id": "enabled", "label": "Enabled", "type": "boolean"}]}
      ]
    }
    ```

### Campos dinámicos { #dynamic-fields }

Un plugin habilitado puede definir `get_fields(self, context)` para construir sus campos de configuración al detectarlo. Por ejemplo:

```python
class Plugin:
    def get_fields(self, context):
        saved_name = context["settings"].get("name", "")
        return [{"id": "name", "label": "Name", "type": "string",
                 "default": saved_name}]
```

El contexto de detección contiene `settings`, `data_dir`, `code_dir`, `logger` y `dispatcharr`. `settings` contiene los valores guardados antes de combinar los valores predeterminados y es posible que `data_dir` aún no exista. `get_fields` tiene prioridad sobre el atributo `fields` de la clase. Un resultado vacío usa los campos del manifiesto. Los campos se regeneran al detectar o recargar el plugin. Los cambios de un catálogo por sí solos no provocan esa regeneración. Si el plugin está deshabilitado, Dispatcharr usa los campos del manifiesto sin importar su código.

Consulta [Directorios supervisados](storage-and-lifecycle.md#watched-directories) para ver las funciones del sistema de archivos disponibles durante la detección.
