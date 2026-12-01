Variables de entorno opcionales para ajustar la prioridad de varias tareas. Valores más bajos = mayor prioridad. Rango: -20 (más alto) a 19 (más bajo). Los valores negativos requieren `cap_add: SYS_NICE`

- `UWSGI_NICE_LEVEL` - Define prioridad para uWSGI, FFmpeg y streaming. La prioridad predeterminada es 0; se recomienda -5 para alta prioridad
- `CELERY_NICE_LEVEL` - Define prioridad para Celery, EPG y otras tareas en background. La prioridad predeterminada es 5

!!! example "Ejemplo"
    ```yaml
        environment:
          - UWSGI_NICE_LEVEL=-5
          - CELERY_NICE_LEVEL=5

        cap_add:
          - SYS_NICE
    ```
