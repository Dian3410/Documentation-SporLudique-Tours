# Mise en place d'un reverse proxy en https

## 1. Mise en place de TLS

- Dans le répertoire /etc/nginx effectuez:

```
sudo mkdir /tls/ 
```

- Dans le répertoire /etc/nginx/tls effectuez:

```
sudo mkdir /certificats_serv_web/
```

```
sudo mkdir /certificats_serv_support/
```

- On effectue un scp du reverse proxy vers le site web afin de récupérer le fichier chaine de confiance et la clés privé du certificat

> scp morgan@10.0.130.112:/home/morgan/pki-group/serveur/certificats/fullchain.pem /home/morgan/

> scp morgan@10.0.130.112:/home/morgan/pki-group/serveur/cles/wildcard.key /home/morgan/

- On effectue un déplacement des du fichier de chaine de confiance et de la clés privé dans le répertoire du certificat ticket

```
sudo mv /home/morgan/fullchain.pem /etc/nginx/tls/certificats_serv_support/
```

```
sudo mv /home/morgan/wildcard.key /etc/nginx/tls/certificats_serv_support/
```

- On copie la clés privé et la chaine de confiance dans le répertoire du certificat web 

```
sudo cp fullchain.pem /etc/nginx/tls/certificats_serv_web/
```

```
sudo cp wildcard.key /etc/nginx/tls/certificats_serv_web/
```

- Créez un fichier de configuration pour le site web de tours en https

> sudo nano /etc/nginx/sites-available/https_web_tours.conf

```
server {
    listen 80;
    server_name www.tours.sportludique.fr;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name www.tours.sportludique.fr;

    ssl_certificate /etc/nginx/tls/certificats_serv_web/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/certificats_serv_web/wildcard.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://192.168.233.2:80;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

- Créez un fichier de configuration pour le site de ticketting en https

> sudo nano /etc/nginx/sites-available/https_support.conf

```
server {
    listen 80;
    server_name support.tours.sportludique.fr;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name support.tours.sportludique.fr;

    ssl_certificate /etc/nginx/tls/certificats_serv_support/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/certificats_serv_support/wildcard.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://192.168.233.4:80;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

- Redémarrez le service nginx

```
sudo systemctl restart nginx
```

- Vérifiez la syntaxe du fichier de la configuration
```
sudo nginx -t
```

- Résultats attendu:

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
```

```
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

- Activer les sites 

```
sudo ln -s /etc/nginx/sites-available/https_web_tours.conf /etc/nginx/sites-enabled/
```

```
sudo ln -s /etc/nginx/sites-available/https_support.conf /etc/nginx/sites-enabled/
```
- Désactiver les sites inutiles 

```
sudo rm "fichier"
```

- Afin que les sites soient accessibles en interne et en externe, il faut établir des règles de filtrage

> En interne:

| État | Action | Source   | Destination                 | Port dest  | Protocole | Inspection de sécurité |
|:----:|:------:|:---------|:----------------------------|:-----------|:---------:|:----------------------:|
| on   | passer | any | réseau_dmz_pub (192.168.233.0/24)| HTTP,HTTPS       | /         |     IPS                |

> En externe:

| État | Action | Source   | Destination                 | Port dest  | Protocole | Inspection de sécurité |
|:----:|:------:|:---------|:----------------------------|:-----------|:---------:|:----------------------:|
| on   | passer | any | reverse_proxy (192.168.233.25)| HTTP,HTTPS      | /         |     IPS                |


- Configurez la redirection de port du routeur vers le reverse proxy sur le r1 et r2

> conf r1:

```
routeur_tours_R1# conf t
routeur_tours_R1(config)# ip nat inside source static tcp 192.168.233.25 443 interface GigabitEthernet0/1 443
routeur_tours_R1(config)# end
routeur_tours_R1# write memory
```

> conf r2
172.28.65.120
```
routeur_tours_R2# conf t
routeur_tours_R2(config)# ip nat inside source static tcp 192.168.233.25 443 interface GigabitEthernet0/1 443
routeur_tours_R2(config)# end
routeur_tours_R2# write memory
```

- Testez une requête http vers les sites:

> http://www.sportludique.fr  
> https://support.sportludique.fr

- Ils doivent tout deux rediriger la requête en HTTPS et afficher le contenu du site


## Configurons le site web mail

- Dans le répertoire /etc/nginx/tls 
> faites: sudo mkdir certificats_serv_mail


- Dans /etc/nginx/tls/certificats_serv_web
> faire: sudo cp fullchain.pem wildcard.key //etc/nginx/tls/certificats_serv_mail/


- Dans le répertoire /etc/nginx/sites-available
> faire: sudo nano https_mail.conf

```
server {
    listen 80;
    server_name mail.tours.sportludique.fr;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name mail.tours.sportludique.fr;

    ssl_certificate /etc/nginx/tls/certificats_serv_mail/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/certificats_serv_mail/wildcard.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass https://192.168.233.3:443;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

- Redémarrez le service nginx

```
sudo systemctl restart nginx
```

- Vérifier la syntaxe de la conf

```
sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

- Activer le site

```
sudo ln -s /etc/nginx/sites-available/https_mail.conf /etc/nginx/sites-enabled/
```

- Tester le site

```
https:/mail.tours.sportludique.fr
```

> Le site doit afficher le bon contenu.
