# Nginx Reverse Proxy Configuration

## Overview

This project uses an existing Nginx container as a reverse proxy to expose multiple Docker services through different domain names.

All incoming HTTP/HTTPS requests go through Nginx, which forwards them to the appropriate container based on the requested domain.

Each application can run in its own Docker Compose project while sharing the same Nginx reverse proxy.

## Architecture

```text
                    INTERNET
                        |
                   Ports 80/443
                        |
                  NGINX CONTAINER
                  (Reverse Proxy)
                        |
              Shared Docker Network
                  proxy-network
                   /          \
                  /            \
          api.domain.com     mydomain.com
                |                 |
          API Container     Frontend Container
             :5500               :5173
```

## 1. Docker Networking

Since Nginx and applications run in separate Docker Compose projects, they need a shared external Docker network.

Create the network once:

```bash
docker network create proxy-network
```

### Nginx Docker Compose

```yaml
services:
  nginx:
    # Existing configuration...
    networks:
      - default
      - proxy-network

networks:
  proxy-network:
    external: true
```

### Application Docker Compose

```yaml
services:
  frontend:
    # Existing configuration...
    networks:
      - proxy-network

networks:
  proxy-network:
    external: true
```

Containers can now communicate using their Docker Compose service names. For example:

```text
http://frontend:5173
```

Application ports do not need to be exposed publicly.

## 2. DNS Configuration

Every domain must point to your server's public IP address.

Create the following DNS A records:

| Type | Name | Value |
|---|---|---|
| A | api | Server public IP |
| A | @ | Server public IP |
| A | www | Server public IP |

Make sure ports 80 and 443 are accessible through your server firewall.

## 3. HTTPS and SSL Certificates

HTTPS is managed centrally by Nginx using SSL certificates issued by Let's Encrypt through Certbot.

Each domain needs its own certificate, or a certificate covering all relevant domain names.

### Certificate storage

Create a persistent directory for certificates:

```text
nginx/
├── docker-compose.yml
├── conf.d/
│   └── default.conf
└── certbot/
    ├── conf/
    └── www/
```

### Docker Compose configuration

Mount the certificate directories into Nginx:

```yaml
services:
  nginx:
    image: nginx:latest
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./conf.d:/etc/nginx/conf.d
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    networks:
      - proxy-network

  certbot:
    image: certbot/certbot
    volumes:
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot

networks:
  proxy-network:
    external: true
```

### Initial HTTP configuration

Before requesting certificates, configure Nginx to serve the ACME challenge:

```nginx
server {
    listen 80;
    server_name mydomain.com www.mydomain.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}
```

Repeat this for each domain, or include multiple domain names in a single server block.

### Request SSL certificates

Start Nginx and request certificates:

```bash
docker compose up -d nginx
```

For the main domain:

```bash
docker compose run --rm certbot certonly \
  --webroot \
  --webroot-path=/var/www/certbot \
  -d mydomain.com \
  -d www.mydomain.com
```

For the API domain:

```bash
docker compose run --rm certbot certonly \
  --webroot \
  --webroot-path=/var/www/certbot \
  -d api.domain.com
```

Certificates and private keys will be stored under:

```text
/etc/letsencrypt/live/<domain-name>/
```

## 4. HTTPS Nginx Configuration

Once certificates have been issued, configure your server blocks.

Example:

```nginx
# Frontend
server {
    listen 80;
    server_name mydomain.com www.mydomain.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name mydomain.com www.mydomain.com;

    ssl_certificate /etc/letsencrypt/live/mydomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/mydomain.com/privkey.pem;

    location / {
        proxy_pass http://frontend:5173;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# API
server {
    listen 80;
    server_name api.domain.com;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name api.domain.com;

    ssl_certificate /etc/letsencrypt/live/api.domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.domain.com/privkey.pem;

    location / {
        proxy_pass http://api:5500;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

After updating the configuration:

```bash
docker exec nginx nginx -t
docker exec nginx nginx -s reload
```

## 5. Certificate Renewal

Let's Encrypt certificates expire after 90 days. Certbot can renew them automatically.

Run a renewal check:

```bash
docker compose run --rm certbot renew
```

For production, schedule this command using a cron job, for example twice daily:

```cron
0 0,12 * * * cd /path/to/nginx && docker compose run --rm certbot renew --quiet && docker exec nginx nginx -s reload
```

The reload ensures Nginx picks up renewed certificates.

## 6. Deployment and Maintenance

After modifying the Compose files or Nginx configuration:

1. Start or recreate containers:

```bash
docker compose up -d
```

2. Test Nginx:

```bash
docker exec nginx nginx -t
```

3. Reload Nginx:

```bash
docker exec nginx nginx -s reload
```

## Important Notes

- Only Nginx should expose ports 80 and 443 publicly.
- Application containers should communicate through `proxy-network`.
- Docker service names are used as internal hostnames.
- Certificate directories must persist across container restarts.
- Never commit private SSL keys to Git.
- DNS records must point to your VPS public IP.
- Certbot renewal must be automated.
- Nginx must be reloaded after successful certificate renewal.
- HTTP requests should redirect to HTTPS, except ACME challenge requests.

This architecture provides centralized HTTPS management and allows new applications to be deployed independently without creating additional reverse proxies.