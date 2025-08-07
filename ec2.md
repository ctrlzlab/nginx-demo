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

