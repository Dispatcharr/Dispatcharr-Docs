# Publicar en el registro oficial de plugins { #publish-to-the-official-plugin-registry }

--8<-- "docs/es/plugins/development/.version.md"

El repositorio oficial de [plugins de Dispatcharr](https://github.com/Dispatcharr/Plugins) es un registro de distribución. Desarrolla, prueba y mantén tu plugin en tu propio repositorio o espacio de trabajo antes de enviarlo.

Antes de enviarlo, comprueba que el paquete funciona en Dispatcharr, solicita solo las capacidades necesarias, incluye metadatos y documentación útiles y tiene una licencia admitida.

!!! info "Información"
    El registro oficial distribuye versiones revisadas. Conserva el repositorio de código, las pruebas y el proceso de publicación de tu plugin.

## Elegir un modelo de contribución { #choose-a-contribution-model }

El registro oficial acepta dos modelos de contribución:

- **Plugin externo:** mantén el plugin en un repositorio público propio y ofrece un ZIP versionado por HTTPS. El registro cataloga, verifica y vuelve a publicar esa versión, junto con sus metadatos.
- **Plugin estándar:** envía el código fuente al directorio `plugins/<slug>/` del registro. El registro empaqueta el código para distribuirlo.

Elige el modelo que se ajuste al mantenimiento y la publicación de tu plugin. La guía de contribución del registro define los requisitos vigentes de metadatos, versionado, validación y publicación.

## Publicar una versión preliminar { #publish-a-prerelease }

Para publicar una versión candidata, usa un sufijo SemVer como `1.2.3-rc.1`. Los metadatos de `latest` siguen apuntando a la versión estable y el registro conserva una sola versión candidata por plugin. Para publicar una versión preliminar debe existir una versión estable previa con el mismo número de versión base.

Consulta las reglas vigentes para validar y reemplazar versiones preliminares en la guía de contribución.

## Enviar tu plugin { #submit-your-plugin }

Sigue el proceso descrito en la [guía oficial para contribuir plugins](https://github.com/Dispatcharr/Plugins/blob/main/CONTRIBUTING.md).

Allí encontrarás las reglas sobre los siguientes puntos.

- Metadatos obligatorios del catálogo y licencias.
- Nombres y versiones de plugins.
- Requisitos para archivos de versiones externas.
- Metadatos de compatibilidad.
- Validación y revisión de pull requests.
- Archivos generados en cada versión, sumas de verificación y firmas.

Quienes contribuyan también deben seguir el [código de conducta](https://github.com/Dispatcharr/Plugins/blob/main/CODE_OF_CONDUCT.md) del repositorio.

## Documentación relacionada { #related-documentation }

- [Probar y empaquetar un plugin](testing-and-packaging.md)
- [Manifiesto y capacidades](capabilities-and-security.md)
