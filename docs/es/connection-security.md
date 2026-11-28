TLS cifra las conexiones entre Dispatcharr y los servicios externos de Redis y PostgreSQL en [despliegues modulares](installation.md#modular-deployment). Así, las credenciales y los datos no viajan en texto plano por la red.

!!! note "Nota"
    Estos ajustes solo están disponibles en el modo de despliegue modular. El modo AIO usa servicios internos que no requieren cifrado.

### Descripción general { #overview }

Dispatcharr admite tres niveles de seguridad de las conexiones:

| Nivel | Qué hace | Cuándo usarlo |
| ----- | ------------ | ----------- |
| **TLS** | Cifra el tráfico entre Dispatcharr y la base de datos | Las conexiones cruzan un límite de red |
| **TLS con verificación del servidor** | Cifra el tráfico y verifica la identidad del servidor con un certificado de CA | Buscas protección frente a ataques de intermediario |
| **TLS mutuo (mTLS)** | Ambos lados verifican su identidad mediante certificados | El servidor de base de datos requiere autenticación del cliente |

Cada nivel se basa en el anterior. Puedes usar solo cifrado, agregar la verificación del servidor o usar TLS mutuo.

### Montar los certificados { #certificate-volume-mount }

La verificación del servidor y TLS mutuo requieren archivos de certificados accesibles desde el contenedor. Para cifrar una conexión sin verificar la identidad del servidor puedes prescindir de esos archivos.

Monta el directorio que contiene los certificados como volumen de solo lectura:

```yaml
volumes:
  - ./data:/data
  - ./certs:/certs:ro  # TLS certificates
```

Monta el mismo volumen en los servicios `web` y `celery`.

### TLS para Redis { #redis-tls }

| Variable | Obligatoria | Descripción |
| -------- | :------: | ----------- |
| `REDIS_SSL` | Sí | Usa `true` para habilitar TLS |
| `REDIS_SSL_VERIFY` | No | Verifica la identidad del servidor (valor predeterminado: `true`). Usa `false` para certificados autofirmados sin CA |
| `REDIS_SSL_CA_CERT` | No | Ruta al certificado de CA que verifica el servidor |
| `REDIS_SSL_CERT` | No | Ruta al certificado del cliente, si el servidor exige autenticación del cliente |
| `REDIS_SSL_KEY` | No | Ruta a la clave privada del cliente, si el servidor exige autenticación del cliente |

??? example "Redis TLS — cifrado, sin verificación"
    ```yaml
    environment:
      - REDIS_SSL=true
      - REDIS_SSL_VERIFY=false
    ```

??? example "TLS de Redis con verificación del servidor"
    ```yaml
    environment:
      - REDIS_SSL=true
      - REDIS_SSL_VERIFY=true
      - REDIS_SSL_CA_CERT=/certs/redis/ca.crt
    ```

??? example "TLS mutuo de Redis"
    ```yaml
    environment:
      - REDIS_SSL=true
      - REDIS_SSL_VERIFY=true
      - REDIS_SSL_CA_CERT=/certs/redis/ca.crt
      - REDIS_SSL_CERT=/certs/redis/client.crt
      - REDIS_SSL_KEY=/certs/redis/client.key
    ```

### TLS para PostgreSQL { #postgresql-tls }

| Variable | Obligatoria | Descripción |
| -------- | :------: | ----------- |
| `POSTGRES_SSL` | Sí | Usa `true` para habilitar TLS |
| `POSTGRES_SSL_MODE` | No | Modo de verificación del servidor (valor predeterminado: `verify-full`). Opciones: `verify-full`, `verify-ca` y `require` |
| `POSTGRES_SSL_CA_CERT` | No | Ruta al certificado de CA que verifica el servidor |
| `POSTGRES_SSL_CERT` | No | Ruta al certificado del cliente, si el servidor exige autenticación del cliente |
| `POSTGRES_SSL_KEY` | No | Ruta a la clave privada del cliente, si el servidor exige autenticación del cliente |

**Modos de verificación**

* `verify-full` verifica el certificado del servidor y comprueba que coincida el nombre de host. Es el modo más seguro y el predeterminado.
* `verify-ca` verifica el certificado del servidor sin comprobar el nombre de host.
* `require` cifra la conexión sin verificar la identidad del servidor.

??? example "TLS de PostgreSQL con verificación completa"
    ```yaml
    environment:
      - POSTGRES_SSL=true
      - POSTGRES_SSL_MODE=verify-full
      - POSTGRES_SSL_CA_CERT=/certs/postgres/ca.crt
    ```

??? example "TLS de PostgreSQL sin verificación"
    ```yaml
    environment:
      - POSTGRES_SSL=true
      - POSTGRES_SSL_MODE=require
    ```

??? example "TLS mutuo de PostgreSQL"
    ```yaml
    environment:
      - POSTGRES_SSL=true
      - POSTGRES_SSL_MODE=verify-full
      - POSTGRES_SSL_CA_CERT=/certs/postgres/ca.crt
      - POSTGRES_SSL_CERT=/certs/postgres/client.crt
      - POSTGRES_SSL_KEY=/certs/postgres/client.key
    ```

### Notas importantes { #important-notes }

* Usa las mismas variables de entorno de TLS en los servicios `web` y `celery`.
* Las rutas de certificados se refieren al sistema de archivos del contenedor.
* Dispatcharr verifica las rutas al iniciarse. Si falta un certificado, el inicio falla e indica el archivo que falta.
* Si reemplazas `REDIS_URL` o `CELERY_BROKER_URL` con un valor personalizado, el esquema de la URL (`redis://` o `rediss://`) debe coincidir con `REDIS_SSL`. Dispatcharr genera la URL automáticamente en la mayoría de las instalaciones.
* El panel Connection Security de la [configuración del sistema](system.md#connection-security) muestra el estado actual de TLS para cada servicio.
