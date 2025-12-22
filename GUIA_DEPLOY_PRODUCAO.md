# Guia de Implantação em Produção (Com HTTPS/SSL)

Este guia descreve o passo a passo para colocar a aplicação **N8N Workflow Search Engine** em produção, utilizando **Docker**, **Nginx** como Proxy Reverso e um **Certificado SSL** comercial (adquirido de uma Autoridade Certificadora).

## 📋 Pré-requisitos

1.  Um servidor Linux (Ubuntu/Debian/CentOS) com acesso root ou sudo.
2.  **Docker** e **Docker Compose** instalados no servidor.
3.  Um domínio registrado (ex: `seusite.com`) apontando para o IP do servidor.
4.  Acesso ao terminal do servidor via SSH.

---

## 🚀 Passo 1: Preparar os Certificados SSL

Como você vai comprar um certificado, o processo geralmente segue estes passos:

### 1.1 Gerar a Chave Privada e o CSR (Certificate Signing Request)
No seu servidor (ou na sua máquina local), execute este comando para gerar a chave privada e o arquivo de requisição (CSR) que a certificadora pedirá.

Substitua `seusite.com` pelo seu domínio real.

```bash
# Cria um diretório para organizar os certificados
mkdir -p certs
cd certs

# Gera a chave privada (.key) e o pedido de assinatura (.csr)
openssl req -new -newkey rsa:2048 -nodes \
    -keyout seusite.com.key \
    -out seusite.com.csr
```
*Durante este processo, você terá que responder algumas perguntas (País, Estado, Organização, Common Name = seu domínio).*

### 1.2 Comprar o Certificado
1.  Vá ao site onde comprará o SSL.
2.  Quando pedirem o **CSR**, copie todo o conteúdo do arquivo `seusite.com.csr` gerado acima e cole no formulário deles.
3.  Complete a validação (geralmente por e-mail ou DNS).

### 1.3 Baixar e Organizar os Arquivos
A certificadora enviará um arquivo ZIP contendo:
*   O certificado do seu domínio (ex: `seusite_com.crt` ou `.pem`)
*   Os certificados intermediários/raiz (CA Bundle, ex: `ca_bundle.crt`)

Você precisa combinar o certificado do domínio e o bundle em um único arquivo para o Nginx (o certificado do domínio deve vir primeiro).

```bash
# Exemplo de concatenação (os nomes dos arquivos podem variar)
cat seusite_com.crt ca_bundle.crt > seusite.com.fullchain.crt
```

**Resultado Final Esperado:**
Você deve ter dois arquivos principais na pasta `certs/` do projeto:
1.  `seusite.com.key` (Sua chave privada gerada no passo 1.1)
2.  `seusite.com.fullchain.crt` (O certificado assinado completo)

---

## 🐳 Passo 2: Configuração do Docker para Produção

Vamos criar uma configuração que levanta dois containers:
1.  **App (Python):** Roda a aplicação na porta 8000.
2.  **Nginx:** Recebe as conexões na porta 80 (HTTP) e 443 (HTTPS), gerencia o SSL e encaminha para o App.

### 2.1 Criar arquivo `nginx.conf`
Crie um arquivo chamado `nginx.conf` na raiz do projeto com o seguinte conteúdo.

**⚠️ Importante:** Substitua `seusite.com` pelo seu domínio real e verifique se os nomes dos arquivos de certificado correspondem aos que você gerou.

```nginx
events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    # Configuração de Logs
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    upstream app_server {
        server app:8000;
    }

    # Redireciona todo tráfego HTTP para HTTPS
    server {
        listen 80;
        server_name seusite.com www.seusite.com;
        return 301 https://$host$request_uri;
    }

    # Servidor HTTPS principal
    server {
        listen 443 ssl;
        server_name seusite.com www.seusite.com;

        # Certificados SSL
        ssl_certificate     /etc/nginx/certs/seusite.com.fullchain.crt;
        ssl_certificate_key /etc/nginx/certs/seusite.com.key;

        # Configurações de Segurança SSL recomendadas
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers on;

        # Proxy para a Aplicação Python
        location / {
            proxy_pass http://app_server;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            # Timeouts (ajuste se necessário para requests longos)
            proxy_read_timeout 120s;
            proxy_connect_timeout 120s;
        }
    }
}
```

### 2.2 Criar `docker-compose.prod.yml`
Crie este arquivo na raiz para não sobrescrever seu ambiente de desenvolvimento.

```yaml
services:
  app:
    build: 
      context: .
      dockerfile: Dockerfile
    container_name: n8n_workflows_app
    restart: always
    volumes:
      # Persistir o banco de dados SQLite para não perder o índice ao reiniciar
      - ./database:/app/database
      # (Opcional) Se quiser atualizar workflows sem rebuildar a imagem:
      # - ./workflows:/app/workflows
    environment:
      - PYTHONUNBUFFERED=1

  nginx:
    image: nginx:stable-alpine
    container_name: n8n_workflows_nginx
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      # Configuração do Nginx
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      # Certificados SSL (Monta a pasta local certs dentro do container)
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - app
```

---

## 🛠️ Passo 3: Deploy (Colocando no Ar)

1.  Certifique-se de que os arquivos de certificado (`.key` e `.fullchain.crt`) estão na pasta `certs/` na raiz do projeto.
2.  Certifique-se de que o `nginx.conf` e `docker-compose.prod.yml` foram criados.

Execute o comando para subir a produção:

```bash
docker compose -f docker-compose.prod.yml up -d --build
```

### Verificando se funcionou
*   **Status dos containers:** `docker compose -f docker-compose.prod.yml ps`
*   **Logs da aplicação:** `docker compose -f docker-compose.prod.yml logs -f app`
*   **Logs do Nginx:** `docker compose -f docker-compose.prod.yml logs -f nginx`

Acesse `https://seusite.com` no navegador. O cadeado de segurança deve aparecer.

---

## 🔄 Manutenção e Atualizações

### Atualizar a Aplicação
Se você alterar o código ou adicionar novos workflows (e não estiver usando volume para workflows):

1.  Faça as alterações no código.
2.  Reconstrua e reinicie:
    ```bash
    docker compose -f docker-compose.prod.yml up -d --build
    ```

### Backup
O arquivo mais importante é o banco de dados. Você pode fazer backup copiando o arquivo:
`database/workflows.db`

### Renovação do Certificado
Quando seu certificado expirar (geralmente em 1 ano):
1.  Gere um novo CSR (Passo 1.1).
2.  Compre a renovação.
3.  Substitua os arquivos na pasta `certs/`.
4.  Reinicie o Nginx:
    ```bash
    docker compose -f docker-compose.prod.yml restart nginx
    ```

