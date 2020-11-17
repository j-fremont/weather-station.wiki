Update and upgrade packages.
```
[pi@raspberry]$ sudo apt-get update && sudo apt-get upgrade
```

Install and start Nginx.
```
[pi@raspberry]$ sudo apt-get install nginx
[pi@raspberry]$ sudo /etc/init.d/nginx start
[pi@raspberry]$ sudo /etc/init.d/nginx stop
```

Modifier la configuration de Nginx pour jouer le rôle de reverse proxy.
```
[pi@raspberry]$ vi /etc/nginx/sites-available/default
```

Ecrire.
```
server {
        listen 80;

        location / {
                proxy_pass http://192.168.1.10:3000;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }
}
```

Docker.
```
$ docker run --name rpi-nginx-reverse-proxy -d -p 80:80 rpi-nginx-reverse-proxy
```