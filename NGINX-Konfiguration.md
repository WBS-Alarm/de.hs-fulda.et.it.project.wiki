# Konfiguration von NGINX

In der `nginx.conf` ist folgende Konfiguration einzutragen, damit eine parallele Entwicklung von Backend und Frontend stattfinden kann:

    worker_processes  1;
    
    events {
        worker_connections  1024;
    }
    
    http {
        include       mime.types;
        default_type  application/octet-stream;
    
        sendfile        on;
        keepalive_timeout  65;
    
        #gzip  on;
    
        server {
            listen       80;
            server_name  127.0.0.1;
    
            location /wbs/ {
                proxy_pass http://127.0.0.1:8080;
            }
    
            location / {
                proxy_pass http://127.0.0.1:3002;
            }
        }
    }
