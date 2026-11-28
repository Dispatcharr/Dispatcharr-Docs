# Probar y empaquetar un plugin { #test-and-package-a-plugin }

--8<-- "docs/es/plugins/development/.version.md"

Desarrolla y prueba el plugin en su propio repositorio o espacio de trabajo local. El registro oficial de plugins de Dispatcharr distribuye versiones revisadas. Mantén un entorno de desarrollo y un proceso de pruebas propios.

## Probar localmente { #test-locally }

Coloca el directorio del plugin en `data/plugins/` en una instalación estándar con Compose. Después de modificar los archivos, recarga los plugins desde la interfaz. Dispatcharr no supervisa el sistema de archivos ni recarga el código automáticamente.

Antes de empaquetar el plugin, completa estas comprobaciones.

1. Recarga el plugin y confirma que el nombre, la versión, la descripción, los campos y las acciones se muestran como esperas.
2. Habilita el plugin y aprueba todas las capacidades solicitadas.
3. Guarda valores para cada tipo de campo de configuración que usa el plugin y prueba valores no válidos cuando corresponda.
4. Ejecuta cada acción manual y confirma que los errores aportan información útil al administrador.
5. Activa cada evento al que esté suscrito y comprueba que el plugin maneja los campos opcionales ausentes.
6. Prueba la deshabilitación, la recarga y la eliminación. Confirma que `stop()` libera los recursos.
7. Consulta el progreso y el historial de las tareas en segundo plano. Para los servicios persistentes, prueba el reinicio del worker y el traspaso a otro líder.
8. Reinicia Dispatcharr y confirma que el plugin lee los datos persistentes de `context["data_dir"]`.
9. Si el plugin usa campos de archivo, comprueba que los archivos se conservan al actualizar y que se respeta la decisión sobre los datos al desinstalar. Revisa si es necesario volver a subir archivos antiguos guardados en el directorio de código.
10. Si el plugin usa gestores de contexto para sockets, prueba la liberación de recursos al salir normalmente y al producirse una excepción. Verifica que las operaciones de red requieran las capacidades correspondientes.

La suite `python manage.py test` valida Dispatcharr. Mantén pruebas para el código y las dependencias de tu plugin.

## Preparar un archivo importable { #prepare-an-importable-archive }

El paquete del plugin debe incluir código Python que Dispatcharr pueda cargar:

- Un archivo `plugin.py` que exporte `Plugin`.
- O un paquete cuyo `__init__.py` exporte `Plugin`.

Incluye `plugin.json` para que Dispatcharr pueda leer los metadatos y la interfaz antes de habilitar el plugin. Incluye `logo.png` si quieres mostrar una imagen personalizada.

Usa un nombre claro para el directorio del plugin y prueba el ZIP final desde **My Plugins** antes de distribuirlo. Dispatcharr admite archivos del plugin en la raíz del ZIP o en subdirectorios. Usa una estructura sencilla con un único punto de entrada.

La importación directa de un ZIP no verifica todos los campos del manifiesto ni aplica los metadatos de compatibilidad. Prueba el mismo archivo que instalarán los usuarios.

??? warning "Usa un solo punto de entrada"
    Dispatcharr puede detectar el punto de entrada en la raíz del ZIP o en sus subdirectorios. Incluye un único punto de entrada, `plugin.py` o el `__init__.py` de un paquete, para que quede claro qué código se carga.

## Compatibilidad y versiones { #compatibility-and-releases }

Para publicar mediante un repositorio, usa `min_dispatcharr_version` y `max_dispatcharr_version` para indicar las versiones compatibles de Dispatcharr. Plugin Hub consulta esos datos al evaluar la instalación o la actualización.

La importación directa de ZIP no aplica esos metadatos. Documenta las versiones compatibles en el README del plugin y en las notas de publicación.

Elige un esquema de versionado que facilite identificar actualizaciones. El registro oficial admite versiones estables SemVer como `1.2.3` y preliminares como `1.2.3-rc.1`. Una versión preliminar requiere una versión estable previa con el mismo número base.

## Antes de publicar { #before-publishing }

Antes de enviar un plugin a un registro:

- Prueba el archivo empaquetado en una instalación limpia.
- Revisa las capacidades y elimina las solicitudes innecesarias.
- Incluye un README con instrucciones de instalación, configuración y solución de problemas.
- Incluye una licencia y los datos de contacto de quienes mantienen el plugin.
- Documenta servicios externos, credenciales, puertos y dependencias.
- Comprueba que el plugin se pueda actualizar, deshabilitar y recargar de forma segura.

Para el proceso de envío oficial, consulta [Publicar en el registro oficial de plugins](publishing.md).
