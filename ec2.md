## INstall NGINX
```bash
sudo apt update
sudo apt install -y nginx
```

## Some Useful Commands
```bash
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl stop nginx
sudo systemctl status nginx
```

## Edit the NGINX Configuration
```bash
sudo vim /etc/nginx/conf.d/risktalk.conf

upstream au_backend {
    server 13.210.120.3:80;
}

upstream us_backend {
    server 18.119.153.154:80;
}


server {
    listen 80;
    server_name risktalk;

    location /au/ {
        proxy_pass http://au_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /us/ {
        proxy_pass http://us_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

$ systemctl reload nginx
```

### Now test with the reverse Proxy

```bash
➤ curl -s -D - http://52.62.3.71/au/ | grep X-Upstream-IP

X-Upstream-IP: 13.210.120.3:80
anisur@anisur:~/g/s/c/nginx-demo|main⚡*?
➤ curl -s -D - http://52.62.3.71/us/ | grep X-Upstream-IP

X-Upstream-IP: 18.119.153.154:80

```

### While DNS resolving add TLS
```bash
➤ sudo apt update
➤ sudo apt install certbot python3-certbot-nginx -y
➤ sudo certbot --nginx -d risktalk.ctrlzlab.app

    Deploying certificate
    Successfully deployed certificate for risktalk.ctrlzlab.app to /etc/nginx/conf.d/risktalk.conf
    Congratulations! You have successfully enabled HTTPS on https://risktalk.ctrlzlab.app
    
    - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
    If you like Certbot, please consider supporting our work by:
     * Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
     * Donating to EFF:                    https://eff.org/donate-le


```
After that, the `/etc/nginx/conf.d/risktalk.conf` looks like below:
```text
upstream au_backend {
    server 13.210.120.3:80;
}

upstream us_backend {
    server 18.119.153.154:80;
}


server {
    server_name risktalk.ctrlzlab.app;

    location /au/ {
        proxy_pass http://au_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
	add_header X-Upstream-IP $upstream_addr;
    }

    location /us/ {
        proxy_pass http://us_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
	add_header X-Upstream-IP $upstream_addr;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/risktalk.ctrlzlab.app/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/risktalk.ctrlzlab.app/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}




server {
    if ($host = risktalk.ctrlzlab.app) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name risktalk.ctrlzlab.app;
    return 404; # managed by Certbot


}
```

https://risktalk.ctrlzlab.app/ -> It'll resolve the basic NGINX server, which working as reverse proxy
https://risktalk.ctrlzlab.app/au/ -> It'll resolve to Australia Server
https://risktalk.ctrlzlab.app/us/ -> It'll resolve to USA Server


After subdomain add:

```text
upstream au_backend {
    server 13.210.120.3:80;
}

upstream us_backend {
    server 18.119.153.154:80;
}

# ============================
# Main domain: risktalk.ctrlzlab.app
# ============================
server {
    server_name risktalk.ctrlzlab.app;

    location /au/ {
        proxy_pass http://au_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        add_header X-Upstream-IP $upstream_addr;
    }

    location /us/ {
        proxy_pass http://us_backend/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        add_header X-Upstream-IP $upstream_addr;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/risktalk.ctrlzlab.app/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/risktalk.ctrlzlab.app/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

# ============================
# Redirect main HTTP to HTTPS
# ============================
server {
    listen 80;
    server_name risktalk.ctrlzlab.app;

    return 301 https://$host$request_uri;
}

# ============================
# NEW: Redirect all subdomains (*.risktalk.ctrlzlab.app)
# ============================
server {
    listen 80;
    listen 443 ssl;

    server_name *.risktalk.ctrlzlab.app;

    # Reuse your SSL cert
    ssl_certificate /etc/letsencrypt/live/risktalk.ctrlzlab.app/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/risktalk.ctrlzlab.app/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # Redirect all wildcard subdomains to the main domain
    return 301 https://risktalk.ctrlzlab.app$request_uri;
    # OR redirect to a specific page (uncomment below instead if desired)
    # return 301 https://risktalk.ctrlzlab.app/au/app/login;
}


```



## Route53 DNS


