O TLS criptografa conexões entre o Dispatcharr e serviços externos Redis/PostgreSQL em [implantações modulares](/Dispatcharr-Docs/installation/#modular-deployment). Isso impede que credenciais e dados sejam enviados em texto puro pela rede.

!!! note
    A segurança de conexão está disponível apenas no modo de implantação modular. O modo AIO usa serviços internos que não requerem criptografia.

### Visão Geral

Três níveis de segurança de conexão são suportados:

| Nível | O que faz | Quando usar |
| ----- | --------- | ----------- |
| **TLS** | Criptografa o tráfego entre o Dispatcharr e o banco de dados | Conexões cruzam um limite de rede |
| **TLS + Verificação de Servidor** | Criptografa o tráfego e verifica a identidade do servidor usando um certificado CA | Proteção contra ataques man-in-the-middle |
| **Mutual TLS (mTLS)** | Ambos os lados verificam um ao outro com certificados | O servidor de banco de dados requer autenticação de cliente |

Cada nível se baseia no anterior. Você pode ativar a criptografia sem verificação, ou verificação sem mutual TLS.

### Volume Mount de Certificados

A verificação de servidor e o mutual TLS requerem que os arquivos de certificado estejam acessíveis dentro do contêiner. Se você estiver apenas criptografando a conexão sem verificação, nenhum arquivo de certificado é necessário.

Monte um diretório contendo seus certificados como volume somente leitura:

```yaml
volumes:
  - ./data:/data
  - ./certs:/certs:ro  # TLS certificates
```

Monte o mesmo volume nos serviços `web` e `celery`.

### Redis TLS

| Variável | Obrigatório | Descrição |
| -------- | :---------: | --------- |
| `REDIS_SSL` | Sim | Defina como `true` para ativar TLS |
| `REDIS_SSL_VERIFY` | Não | Verifica a identidade do servidor (padrão: `true`). Defina como `false` para certificados autoassinados sem CA |
| `REDIS_SSL_CA_CERT` | Não | Caminho para o certificado CA usado para verificar o servidor |
| `REDIS_SSL_CERT` | Não | Caminho para o certificado do cliente (apenas se o servidor requer autenticação de cliente) |
| `REDIS_SSL_KEY` | Não | Caminho para a chave privada do cliente (apenas se o servidor requer autenticação de cliente) |

??? example "Redis TLS — criptografado, sem verificação"
    ```yaml
    environment:
      - REDIS_SSL=true
      - REDIS_SSL_VERIFY=false
    ```

??? example "Redis TLS — criptografado com verificação de servidor"
    ```yaml
    environment:
      - REDIS_SSL=true
      - REDIS_SSL_VERIFY=true
      - REDIS_SSL_CA_CERT=/certs/redis/ca.crt
    ```

??? example "Redis mTLS — autenticação mútua"
    ```yaml
    environment:
      - REDIS_SSL=true
      - REDIS_SSL_VERIFY=true
      - REDIS_SSL_CA_CERT=/certs/redis/ca.crt
      - REDIS_SSL_CERT=/certs/redis/client.crt
      - REDIS_SSL_KEY=/certs/redis/client.key
    ```

### PostgreSQL TLS

| Variável | Obrigatório | Descrição |
| -------- | :---------: | --------- |
| `POSTGRES_SSL` | Sim | Defina como `true` para ativar TLS |
| `POSTGRES_SSL_MODE` | Não | Quão rigorosamente verificar o servidor (padrão: `verify-full`. Opções: `verify-full`, `verify-ca`, `require` |
| `POSTGRES_SSL_CA_CERT` | Não | Caminho para o certificado CA usado para verificar o servidor |
| `POSTGRES_SSL_CERT` | Não | Caminho para o certificado do cliente (apenas se o servidor requer autenticação de cliente) |
| `POSTGRES_SSL_KEY` | Não | Caminho para a chave privada do cliente (apenas se o servidor requer autenticação de cliente) |

**Modos de verificação:**

* `verify-full` — verifica o certificado do servidor e confere se o hostname corresponde (mais seguro, padrão)
* `verify-ca` — verifica o certificado do servidor mas não confere o hostname
* `require` — criptografa a conexão mas não verifica a identidade do servidor

??? example "PostgreSQL TLS — criptografado com verificação completa"
    ```yaml
    environment:
      - POSTGRES_SSL=true
      - POSTGRES_SSL_MODE=verify-full
      - POSTGRES_SSL_CA_CERT=/certs/postgres/ca.crt
    ```

??? example "PostgreSQL TLS — criptografado, sem verificação"
    ```yaml
    environment:
      - POSTGRES_SSL=true
      - POSTGRES_SSL_MODE=require
    ```

??? example "PostgreSQL mTLS — autenticação mútua"
    ```yaml
    environment:
      - POSTGRES_SSL=true
      - POSTGRES_SSL_MODE=verify-full
      - POSTGRES_SSL_CA_CERT=/certs/postgres/ca.crt
      - POSTGRES_SSL_CERT=/certs/postgres/client.crt
      - POSTGRES_SSL_KEY=/certs/postgres/client.key
    ```

### Notas Importantes

* As variáveis de ambiente TLS devem corresponder entre os serviços `web` e `celery`
* Os caminhos dos certificados referem-se a caminhos dentro do contêiner, não no host
* O Dispatcharr valida os caminhos dos arquivos de certificado na inicialização e falhará com uma mensagem de erro clara se um arquivo não for encontrado
* Se você sobrescrever `REDIS_URL` ou `CELERY_BROKER_URL` com um valor personalizado, o esquema da URL (`redis://` vs `rediss://`) deve corresponder à configuração `REDIS_SSL`. A maioria dos usuários não precisa definir isso — o Dispatcharr constrói a URL automaticamente
* O painel Segurança de Conexão nas [Configurações do Sistema](/Dispatcharr-Docs/system/#connection-security) exibe o status atual do TLS para cada serviço
