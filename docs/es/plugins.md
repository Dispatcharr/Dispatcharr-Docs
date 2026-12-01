# Plugins

Los plugins amplían Dispatcharr con integraciones y funciones opcionales. Usa **My Plugins** (Mis plugins) para administrar los plugins instalados en tu instancia y **Find Plugins** (Buscar plugins) para explorar los que publican los repositorios configurados.

## Mis plugins { #my-plugins }

Abre **My Plugins** para ver los plugins instalados. Desde allí puedes hacer lo siguiente.

- Importar un plugin desde un ZIP.
- Habilitar o deshabilitar un plugin.
- Configurar un plugin y ejecutar sus acciones.
- Ver el progreso y el historial de las tareas en segundo plano.
- Recargar el código después de hacer cambios locales.
- Actualizar, eliminar o fijar plugins.

Los plugins importados se almacenan en `/data/plugins`.

Usa el menú de acciones **…** de la tarjeta para habilitar o deshabilitar el plugin, o para fijarlo en la barra lateral o quitarlo de allí. Es posible que debas aprobar sus capacidades antes de habilitarlo. Puedes buscar en los campos de selección única o múltiple con más de diez opciones, incluidas las celdas de las tablas editables.

En la página de detalle del plugin, abre **Tasks** y selecciona **View history** para consultar las ejecuciones. Si una ejecución completada produjo resultados, **Download output** descarga el JSON completo. El historial está sujeto a límites de retención.

Algunas acciones actualizan la configuración o recargan el plugin al terminar. Los cambios sin guardar se conservan al actualizar la configuración. Si ese mismo ajuste cambió en el servidor, tu edición prevalece hasta que la guardes o la descartes.

Al eliminar un plugin con datos guardados, Dispatcharr te pregunta si quieres conservarlos para una instalación futura o eliminarlos. Los directorios de datos vacíos se eliminan automáticamente.

Los archivos que subes desde la configuración del plugin se conservan al actualizarlo. Al eliminar el plugin se aplica tu decisión de conservar o eliminar los datos. Los archivos subidos anteriormente no se migran de forma automática y es posible que debas volver a subirlos después de actualizar.

## Buscar plugins { #find-plugins }

Abre **Find Plugins** para explorar los plugins de los repositorios configurados. El repositorio oficial de plugins de Dispatcharr viene configurado por defecto.

Puedes buscar, filtrar y ordenar los plugins disponibles, instalar los compatibles y actualizar los plugins administrados que ya estén instalados. Usa **Manage Repositories** para agregar o mantener repositorios de terceros. Actualizar un repositorio consulta sus versiones disponibles. Recargar los plugins reinicia su código.

Después de la instalación puedes seleccionar **Enable now** si aparece esa opción. Si el plugin solicita capacidades, revísalas y apruébalas antes de habilitarlo. Si no se puede habilitar, el diálogo permanece abierto para que puedas volver a intentarlo.

## Desarrollar plugins { #develop-plugins }

Consulta estas guías para desarrollar, probar, empaquetar y publicar un plugin de Dispatcharr.

- [Inicio rápido de desarrollo de plugins](plugins/development/quick-start.md)
- [Manifiesto y capacidades](plugins/development/capabilities-and-security.md)
- [Campos de configuración](plugins/development/settings-fields.md)
- [Ejecución, eventos y tareas en segundo plano](plugins/development/runtime-and-events.md)
- [Almacenamiento y ciclo de vida](plugins/development/storage-and-lifecycle.md)
- [Servicios persistentes](plugins/development/persistent-services.md)
- [API e integración](plugins/development/apis-and-integration.md)
- [Migrar un plugin existente](plugins/development/migration.md)
- [Probar y empaquetar un plugin](plugins/development/testing-and-packaging.md)
- [Publicar en el registro oficial de plugins](plugins/development/publishing.md)
