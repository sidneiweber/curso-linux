+++
title = "Nginx e proxy reverso"
weight = 6
description = "Servidor estático, PHP-FPM e proxy reverso para aplicações."
+++

{{% notice note "Porta 80 ocupada" %}}
Apache e Nginx não podem escutar na mesma porta. Para praticar, use uma VM separada ou
pare o Apache (`sudo systemctl disable --now apache2`).
{{% /notice %}}

```bash
sudo apt install nginx
```

A estrutura no Debian é parecida com a do Apache: `sites-available/` e `sites-enabled/`
(sem comandos `a2en*` — crie o link com `ln -s`).

## Site estático com PHP

`/etc/nginx/sites-available/www.curso.lan`:

```nginx
server {
    listen 80;
    server_name www.curso.lan;
    root /var/www/www.curso.lan;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
    }

    access_log /var/log/nginx/www.curso.lan.access.log;
    error_log  /var/log/nginx/www.curso.lan.error.log;
}
```

```bash
sudo ln -s /etc/nginx/sites-available/www.curso.lan /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

## Proxy reverso

Aplicações modernas (Node.js, Python, Go, Java, containers) têm servidor HTTP próprio,
escutando em uma porta local. O Nginx fica na frente, cuidando de TLS, compressão,
cache e logs:

```nginx
server {
    listen 80;
    server_name app.curso.lan;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Teste com uma aplicação qualquer:

```bash
python3 -m http.server 3000 --bind 127.0.0.1 &
curl -H 'Host: app.curso.lan' http://localhost/
```

No Apache, o equivalente é `ProxyPass / http://127.0.0.1:3000/` com os módulos `proxy` e
`proxy_http`.

## Ajustes básicos

Comece pelo `/etc/nginx/nginx.conf`. Procure as diretivas abaixo e **altere a linha que já
existe** (repetir uma diretiva no mesmo contexto faz o `nginx -t` falhar):

```nginx
worker_processes auto;       # no topo: um processo por núcleo de CPU

http {
    server_tokens off;       # não informa a versão do Nginx nas respostas
    gzip on;                 # compacta as respostas
}
```

Por padrão, o `gzip` compacta apenas HTML. Para incluir outros tipos de texto e limitar o número
de requisições por cliente, crie `/etc/nginx/conf.d/ajustes.conf`:

```nginx
gzip_types text/plain text/css application/json application/javascript image/svg+xml;
gzip_min_length 1024;        # não vale a pena compactar respostas minúsculas

# 5 requisições por segundo por IP; 10 MB de memória para acompanhar os clientes
limit_req_zone $binary_remote_addr zone=por_ip:10m rate=5r/s;
```

O limite só vale onde for aplicado. No proxy reverso, dentro de `location /`:

```nginx
limit_req zone=por_ip burst=10 nodelay;   # tolera rajadas de até 10 requisições extras
limit_req_status 429;                     # "Too Many Requests" (o padrão é 503)
```

```bash
sudo nginx -t && sudo systemctl reload nginx
for i in $(seq 30); do curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: app.curso.lan' http://localhost/; done | sort | uniq -c
```

As primeiras requisições retornam `200` e as excedentes, `429`.

{{% notice note %}}
Atrás de outro proxy ou balanceador, `$binary_remote_addr` é o IP **dele**, e todos os clientes
dividem o mesmo limite. Nesse caso, configure antes o módulo `realip`. Só copie valores de guias
de *tuning* depois de medir: o que acelera um teste de carga pode prejudicar a produção.
{{% /notice %}}

## Exercícios

1. Publique `www.curso.lan` e `intranet.curso.lan` no Apache; a intranet deve exigir senha e
   aceitar só a rede interna.
2. Ative HTTPS com um certificado do `mkcert` e redirecione HTTP → HTTPS.
3. Instale PHP-FPM e MariaDB e faça a página `db.php` conectar ao banco.
4. Em outra VM, coloque o Nginx como proxy reverso para uma aplicação na porta 3000.
