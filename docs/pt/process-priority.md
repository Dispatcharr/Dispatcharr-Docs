Variáveis de ambiente opcionais para ajustar a prioridade de várias tarefas. Valores menores = prioridade maior. Intervalo: -20 (mais alta) a 19 (mais baixa). Valores negativos requerem `cap_add: SYS_NICE`

- `UWSGI_NICE_LEVEL` - Define a prioridade para uWSGI, FFmpeg e streaming. Prioridade padrão é 0, recomendado -5 para alta prioridade
- `CELERY_NICE_LEVEL` - Define a prioridade para Celery, EPG e outras tarefas em segundo plano. Prioridade padrão é 5

!!! example
    ```yaml
        environment:
          - UWSGI_NICE_LEVEL=-5
          - CELERY_NICE_LEVEL=5

        cap_add:
          - SYS_NICE
    ```
