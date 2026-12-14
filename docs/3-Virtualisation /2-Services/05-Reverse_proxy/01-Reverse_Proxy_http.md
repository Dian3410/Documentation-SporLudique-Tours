# Mise en place d'un reverse proxy en http

## 1. Installation de Nginx

- Mettez à jour les paquets
```
sudo apt update
```

- Installez nginx

```
sudo apt install nginx -y
```

- Vérifiez le status de nginx

```
sudo systemctl status nginx
```

- Créez un fichier de configuration pour le site de ticketting en http

> sudo nano /etc/nginx/sites-available/http_support.conf

```
server {
    listen 80; # Écoute sur le port 80 (HTTP)
    server_name support.tours.sportludique.fr; # Le nom du serveur web
    
    location / {
        proxy_pass http://192.168.233.4; # Adresse et port du serveur
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Host $host; # Nom du site demander par le client
        proxy_set_header X-Real-IP $remote_addr; # Transmet l'adresse ip du client
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # Conserve les adresses IP qui ont traverser les différents reverse proxies.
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

- En local, effectuez une requête http vers le serveur web

>curl http://192.168.233.4 
> ou 
>http://support.tours.sportludique.fr

- Le contenu du site doit s'afficher

- Créez un fichier de configuration pour le site web de tours en http

> sudo nano /etc/nginx/sites-available/http_web_tours.conf

```
server {
    listen 80; # Écoute sur le port 80 (HTTP)
    server_name www.tours.sportludique.fr; # Le nom du serveur web
    

    location / {
        proxy_pass http://192.168.233.2; # Adresse et port du serveur
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Host $host; # Nom du site demander par le client
        proxy_set_header X-Real-IP $remote_addr; # Transmet l'adresse ip du client
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # Conserve les adresses IP qui ont traverser les différents reverse proxies.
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
sudo ln -s /etc/nginx/sites-available/http_web_tours.conf /etc/nginx/sites-enabled/
```

```
sudo ln -s /etc/nginx/sites-available/http_support.conf /etc/nginx/sites-enabled/
```
- Désactiver les sites inutiles 

```
sudo rm "fichier"
```

- Afin que les sites soient accessibles en interne et en externe, il faut établir des règles de filtrage


> En interne:

| État | Action | Source   | Destination                 | Port dest  | Protocole | Inspection de sécurité |
|:----:|:------:|:---------|:----------------------------|:-----------|:---------:|:----------------------:|
| on   | passer | any | réseau_dmz_pub (192.168.233.0/24)| HTTP       | /         |     IPS                |


> En externe:

| État | Action | Source   | Destination                 | Port dest  | Protocole | Inspection de sécurité |
|:----:|:------:|:---------|:----------------------------|:-----------|:---------:|:----------------------:|
| on   | passer | any | reverse_proxy (192.168.233.25)| HTTP       | /         |     IPS                |


- Effectuez une requête HTTP vers le serveur web le contenu du site doit s'afficher

>curl http://192.168.233.2
> ou 
>http://www.tours.sportludique.fr 
