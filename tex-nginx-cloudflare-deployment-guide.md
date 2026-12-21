# Déployer Tex derrière Nginx, Docker Compose et Cloudflare

Tutoriel de référence --- configuration d'un reverse proxy Nginx
partagé entre plusieurs applications Docker, avec un domaine frontend
et un domaine API protégés par Cloudflare Origin CA.

**Généré avec ChatGPT**.

## 1. Contexte et architecture

L'objectif était de publier l'application **Tex** sur deux domaines :

-   `tex.olwanzo.org` : interface frontend.
-   `texapi.olwanzo.org` : API backend.

Les deux applications sont exécutées dans leurs propres conteneurs
Docker Compose. Un autre projet Docker Compose héberge déjà un conteneur
Nginx qui sert de reverse proxy pour des domaines existants. Plutôt que
de lancer un second proxy qui entrerait en conflit sur les ports
HTTP/HTTPS, nous réutilisons ce Nginx.

L'architecture cible est donc :

``` text
Navigateur
   |
   | HTTPS
   v
Cloudflare (DNS + proxy + TLS)
   |
   | HTTPS vers le serveur, avec Origin CA
   v
VPS : ports 80 et 443
   |
   v
Conteneur Nginx (projet Compose existant)
   |
   +---- http://tex-frontend:5173  -> frontend Tex
   |
   +---- http://tex-backend:5500   -> API Tex
```

Les conteneurs Tex et Nginx doivent partager un réseau Docker. Les noms
`tex-frontend` et `tex-backend` ci-dessus sont des exemples de noms
réseau possibles : dans les directives `proxy_pass` ou `upstream`, il
faut utiliser les **noms de services Compose** ou des alias réseau
réellement déclarés, et non supposer que `container_name` sera toujours
résolu.

### Ports à distinguer

Il existe deux notions de ports :

-   **Port interne du conteneur** : celui sur lequel le processus écoute
    dans le conteneur. Nginx doit utiliser ce port.
-   **Port publié sur l'hôte** : celui qui permet d'accéder au conteneur
    depuis le VPS ou l'extérieur.

Dans notre configuration, les ports applicatifs sont :

  Service           Port interne   Publication constatée sur l'hôte
  -------------- --------------- ----------------------------------
  Frontend Tex            `5173`                        `5173:5173`
  Backend Tex             `5500`                        `5500:5500`
  Nginx            `80` et `443`               `80:80` et `443:443`

Même si le port hôte et le port interne sont identiques ici, Nginx
utilise le **port interne** lorsqu'il communique directement avec le
conteneur sur le réseau Docker.

## 2. Réseau Docker partagé entre plusieurs projets Compose

Docker Compose crée normalement un réseau propre à chaque projet. Le
fait que deux conteneurs soient sur le même VPS ne suffit donc pas à
garantir qu'ils puissent communiquer par leur nom.

Il faut connecter le proxy Nginx et les services Tex à un réseau commun.
Une solution consiste à créer un réseau externe une seule fois :

``` bash
docker network create proxy-network
```

Dans le fichier Compose de Nginx :

``` yaml
services:
  nginx:
    # image, ports et autres paramètres existants...
    networks:
      - proxy-network

networks:
  proxy-network:
    external: true
    name: proxy-network
```

Dans le fichier Compose de Tex, connecter les deux services au même
réseau :

``` yaml
services:
  frontend:
    # configuration existante...
    networks:
      - proxy-network

  backend:
    # configuration existante...
    networks:
      - proxy-network

networks:
  proxy-network:
    external: true
    name: proxy-network
```

Adaptez les noms de services et conservez les autres paramètres de vos
fichiers Compose. Si les conteneurs sont déjà attachés à d'autres
réseaux nécessaires à leur fonctionnement, ne les supprimez pas :
ajoutez simplement le réseau partagé.

### Quel nom utiliser dans Nginx ?

Le nom le plus fiable à utiliser est le **nom du service Compose**. Par
exemple, avec :

``` yaml
services:
  frontend:
    container_name: tex-frontend
```

la cible recommandée est :

``` nginx
proxy_pass http://frontend:5173;
```

`tex-frontend` peut également fonctionner si ce nom est effectivement
disponible comme nom DNS ou alias sur le réseau partagé, mais il ne faut
pas le présumer. Le nom de service `frontend` est l'identifiant DNS
fourni par Compose sur le réseau.

Vérifier les réseaux d'un conteneur :

``` bash
docker inspect <nom-du-conteneur>
```

Lister les réseaux :

``` bash
docker network ls
```

Inspecter le réseau partagé :

``` bash
docker network inspect proxy-network
```

## 3. Organisation des fichiers Nginx

L'objectif est d'ajouter la configuration Tex sans écraser la
configuration qui sert déjà les autres domaines.

Une organisation possible sur l'hôte :

``` text
nginx/
├── docker-compose.yml
├── conf.d/
│   ├── default.conf
│   └── tex.conf
└── ...
```

-   `default.conf` conserve la configuration existante.
-   `tex.conf` contient les nouveaux blocs `server` pour Tex.
-   Les certificats sont conservés hors du dépôt de l'application, dans
    `/etc/nginx/ssl/` sur le VPS.

Dans le Compose de Nginx, monter le répertoire de configuration et le
répertoire des certificats :

``` yaml
services:
  nginx:
    # configuration existante...
    volumes:
      - ./conf.d:/etc/nginx/conf.d:ro
      - /etc/nginx/ssl:/etc/nginx/ssl:ro
```

Adaptez les volumes à votre fichier actuel au lieu de remplacer
aveuglément les autres montages.

### Attention au montage de `conf.d`

Le montage :

``` yaml
- ./conf.d:/etc/nginx/conf.d:ro
```

monte le répertoire complet de l'hôte dans le conteneur. Tous les
fichiers de configuration nécessaires doivent donc être présents dans ce
répertoire.

Un montage d'un seul fichier sur `/etc/nginx/conf.d/default.conf`
remplace le fichier visible à cet emplacement dans le conteneur ; il ne
fusionne pas son contenu avec l'ancien fichier. C'est une cause possible
de perte apparente de configuration.

### Vérifier que Nginx inclut les fichiers

La configuration principale Nginx contient habituellement une directive
de ce type dans le bloc `http` :

``` nginx
include /etc/nginx/conf.d/*.conf;
```

Ne l'ajoutez pas une deuxième fois sans vérifier la configuration
existante. Pour afficher la configuration complète effectivement chargée
:

``` bash
docker exec backend-nginx-1 nginx -T
```

La sortie indique notamment les fichiers inclus et les blocs `server`
actifs. Si les blocs Tex n'apparaissent pas dans cette sortie, Nginx ne
charge pas le fichier attendu : vérifiez le chemin du volume, le nom du
fichier, son extension `.conf` et la directive `include`.

## 4. Configuration du reverse proxy pour Tex

Les services doivent être ciblés par leur nom de service et leur port
**interne**.

Voici un exemple de `tex.conf`. Dans cet exemple, les noms Compose des
services sont `frontend` et `backend`. Remplacez-les s'ils sont
différents dans votre projet.

``` nginx
upstream tex_frontend {
    server frontend:5173;
}

upstream tex_backend {
    server backend:5500;
}

server {
    listen 80;
    server_name tex.olwanzo.org www.tex.olwanzo.org;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name tex.olwanzo.org www.tex.olwanzo.org;

    ssl_certificate /etc/nginx/ssl/origin.pem;
    ssl_certificate_key /etc/nginx/ssl/origin-key.pem;

    location / {
        proxy_pass http://tex_frontend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_redirect off;
        proxy_connect_timeout 100s;
        proxy_send_timeout 600s;
        proxy_read_timeout 600s;
        send_timeout 600s;
    }
}

server {
    listen 80;
    server_name texapi.olwanzo.org www.texapi.olwanzo.org;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name texapi.olwanzo.org www.texapi.olwanzo.org;

    ssl_certificate /etc/nginx/ssl/origin.pem;
    ssl_certificate_key /etc/nginx/ssl/origin-key.pem;

    location / {
        proxy_pass http://tex_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_redirect off;
        proxy_connect_timeout 100s;
        proxy_send_timeout 600s;
        proxy_read_timeout 600s;
        send_timeout 600s;
    }
}
```

Les blocs `upstream` peuvent être placés dans un fichier `.conf`
différent, à condition que ce fichier soit inclus dans le contexte
`http` de Nginx. Chaque nom d'upstream doit être unique. Ne redéclarez
pas un upstream déjà présent dans la configuration existante.

La configuration initiale comprenait également une règle de filtrage de
chemins suspects dans le serveur frontend :

``` nginx
location ~* (\.php$|\.env|wp-login|wp-admin|xmlrpc\.php|phpinfo|php_info|php-info|\.git/|boaform|cgi-bin|\+CSCOE\+|litespeed) {
    return 404;
}
```

Cette règle est optionnelle pour Tex. Elle ne remplace pas une politique
de sécurité applicative et doit être évaluée selon les besoins de
l'application.

## 5. Certificats Cloudflare Origin CA

Cloudflare Origin CA fournit un certificat destiné à sécuriser la
connexion entre Cloudflare et le serveur d'origine. Il ne s'agit pas
d'un certificat public destiné à être directement reconnu par tous les
navigateurs.

Le certificat généré pour Tex doit couvrir les noms de domaine utilisés,
notamment :

-   `tex.olwanzo.org`
-   `www.tex.olwanzo.org`
-   `texapi.olwanzo.org`
-   `www.texapi.olwanzo.org`

Vérifiez les noms réellement sélectionnés lors de la génération du
certificat. Un certificat qui ne couvre pas un nom d'hôte ne sera pas
valide pour ce nom.

### Conserver les certificats hors du dépôt

Un problème rencontré pendant le déploiement était que les fichiers de
certificats disparaissaient du serveur. Les certificats n'étant pas
suivis dans le dépôt Git, le déploiement par `rsync` et le nettoyage de
répertoire rendaient leur emplacement fragile.

La solution retenue est de conserver les certificats dans un répertoire
persistant sur le VPS, en dehors du répertoire synchronisé par le
déploiement :

``` bash
sudo mkdir -p /etc/nginx/ssl
```

Y placer les fichiers :

``` text
/etc/nginx/ssl/origin.pem
/etc/nginx/ssl/origin-key.pem
```

Définir des permissions raisonnables :

``` bash
sudo chmod 644 /etc/nginx/ssl/origin.pem
sudo chmod 600 /etc/nginx/ssl/origin-key.pem
```

Le certificat public peut être lisible ; la clé privée doit rester
protégée. Le montage Docker est en lecture seule :

``` yaml
- /etc/nginx/ssl:/etc/nginx/ssl:ro
```

Vérifier depuis le conteneur :

``` bash
docker exec backend-nginx-1 ls -l /etc/nginx/ssl/
```

Les deux fichiers doivent être visibles aux chemins attendus par les
directives `ssl_certificate` et `ssl_certificate_key`.

**Ne placez pas la clé privée dans le dépôt Git.** Ne l'incluez pas dans
une synchronisation de code applicatif.

## 6. Configuration DNS et SSL/TLS dans Cloudflare

Dans la zone DNS Cloudflare, créer ou vérifier des enregistrements A
pointant vers l'adresse IPv4 publique du VPS :

  Type   Nom            Cible
  ------ -------------- --------------------
  A      `tex`          IP publique du VPS
  A      `www.tex`      IP publique du VPS
  A      `texapi`       IP publique du VPS
  A      `www.texapi`   IP publique du VPS

Les noms exacts et la nécessité de chaque sous-domaine dépendent des URL
que vous souhaitez réellement exposer. Si vous utilisez des
enregistrements CNAME plutôt que des A, adaptez la cible à votre
architecture.

Activez le proxy Cloudflare (nuage orange) pour les enregistrements qui
doivent passer par Cloudflare.

Dans **SSL/TLS**, choisissez **Full (strict)**. Ce mode exige que le
serveur d'origine présente un certificat valide pour le nom demandé et
reconnu par Cloudflare ; un certificat Origin CA est prévu pour ce
scénario.

À retenir :

-   Le navigateur établit une connexion HTTPS avec Cloudflare.
-   Cloudflare établit une connexion HTTPS avec Nginx sur le VPS.
-   Le certificat Origin CA est utilisé sur le serveur d'origine.
-   Si le proxy Cloudflare est désactivé, un navigateur qui contacte
    directement le VPS peut afficher un avertissement de confiance, car
    le certificat Origin CA n'est pas destiné à être approuvé par les
    navigateurs publics.

Vérifiez également que les ports 80 et 443 sont accessibles sur le VPS
et autorisés par le pare-feu. Le port 80 sert ici à rediriger vers HTTPS
; le port 443 reçoit le trafic HTTPS de Cloudflare.

## 7. Déploiement et validation

Après avoir modifié les configurations :

1.  Vérifier que les conteneurs Tex et Nginx partagent le réseau Docker.
2.  Vérifier que les certificats sont présents dans `/etc/nginx/ssl/`
    sur l'hôte et visibles dans le conteneur.
3.  Vérifier que les fichiers `*.conf` sont montés au bon endroit.
4.  Vérifier que les noms de services et les ports internes sont
    corrects.
5.  Tester la configuration Nginx avant de la recharger.

Commandes utiles :

``` bash
docker exec backend-nginx-1 nginx -t
```

Si le test réussit :

``` bash
docker exec backend-nginx-1 nginx -s reload
```

Si le conteneur doit être recréé après un changement de volumes ou de
configuration Compose, exécutez depuis le répertoire du projet Nginx :

``` bash
docker compose up -d --force-recreate nginx
```

Le nom du service Compose Nginx peut être différent de `nginx` ; adaptez
la commande au fichier Compose concerné.

Consulter les journaux :

``` bash
docker logs backend-nginx-1
```

Vérifier les ports publiés :

``` bash
docker ps
```

Vérifier les ports à l'écoute sur l'hôte :

``` bash
sudo ss -tlnp | grep -E ':80|:443'
```

Tester le routage HTTPS localement, en forçant le nom d'hôte :

``` bash
curl -vk https://127.0.0.1/ -H "Host: tex.olwanzo.org"
```

Cette commande est un test de diagnostic local. `-k` désactive la
validation du certificat par curl ; elle ne doit pas être interprétée
comme une validation de la chaîne de confiance. Pour tester la
validation du certificat, utilisez le nom DNS réel et retirez `-k`, en
tenant compte du fait qu'un certificat Origin CA n'est généralement pas
reconnu par le magasin de certificats public de la machine cliente.

Tester le frontend depuis le conteneur Nginx :

``` bash
docker exec backend-nginx-1 curl -I http://frontend:5173
```

Tester le backend :

``` bash
docker exec backend-nginx-1 curl -I http://backend:5500
```

Ces tests supposent que `curl` est installé dans le conteneur Nginx. Si
ce n'est pas le cas, utilisez un conteneur de diagnostic temporaire
attaché au réseau partagé.

## 8. Erreurs rencontrées et diagnostic

### Erreur 1 --- Certificat introuvable

Message rencontré :

``` text
cannot load certificate "/etc/nginx/ssl/origin.pem":
BIO_new_file() failed
No such file or directory
```

**Cause :** Nginx cherchait le certificat dans le conteneur, mais le
fichier n'existait pas à cet emplacement. Les fichiers avaient été
supprimés ou n'étaient pas montés depuis l'hôte.

**Correction :**

-   Stocker les certificats sur le VPS dans `/etc/nginx/ssl/`.
-   Monter ce répertoire dans le conteneur avec `:ro`.
-   Vérifier la présence des fichiers dans le conteneur.
-   Relancer `nginx -t` avant de recharger Nginx.

### Erreur 2 --- Les blocs Tex n'apparaissaient pas dans `nginx -T`

Le diagnostic montrait que les blocs `server` Tex n'étaient pas présents
dans la configuration effective.

**Cause probable :** le fichier avait été modifié sur l'hôte, mais
n'était pas monté dans le conteneur, n'était pas dans le répertoire
inclus, ou n'était pas couvert par le motif `include`.

**Correction :**

-   Vérifier le montage `./conf.d:/etc/nginx/conf.d:ro`.
-   Vérifier que `tex.conf` se trouve bien dans le répertoire monté.
-   Vérifier `include /etc/nginx/conf.d/*.conf;` dans la configuration
    principale.
-   Contrôler le résultat de `docker exec backend-nginx-1 nginx -T`.

### Erreur 3 --- Échec de la connexion HTTPS locale

Commande testée :

``` bash
curl -vk https://127.0.0.1 -H "Host: tex.olwanzo.org"
```

Erreur observée :

``` text
OpenSSL SSL_connect: SSL_ERROR_SYSCALL
```

Ce message ne suffit pas à lui seul à identifier une cause unique. Dans
le contexte du diagnostic, la configuration Tex n'était pas encore
chargée et le certificat configuré était également introuvable. Il
fallait donc d'abord corriger le montage de la configuration et la
présence des certificats, puis refaire le test.

### Erreur 4 --- `connect() failed (111: Connection refused)` vers l'upstream

Message rencontré :

``` text
connect() failed (111: Connection refused) while connecting to upstream,
client: ...,
server: tex.olwanzo.org,
request: "GET /favicon.ico HTTP/1.1",
upstream: "http://172.21.0.4:80/favicon.ico",
host: "tex.olwanzo.org"
```

**Diagnostic :** Nginx avait résolu le nom de l'upstream en adresse IP
(`172.21.0.4`), mais tentait de joindre le port `80`. Le frontend Tex
écoute sur le port interne `5173`, pas sur le port `80`.

Une déclaration incorrecte peut ressembler à ceci :

``` nginx
upstream tex_frontend {
    server frontend;
}
```

La correction est :

``` nginx
upstream tex_frontend {
    server frontend:5173;
}
```

Ou directement :

``` nginx
location / {
    proxy_pass http://frontend:5173;
}
```

Même principe pour le backend, qui écoute sur `5500` :

``` nginx
proxy_pass http://backend:5500;
```

**À retenir :** une erreur `Connection refused` avec une IP résolue
signifie souvent que la résolution DNS Docker fonctionne, mais que le
port ciblé est incorrect ou qu'aucun processus n'écoute sur ce port.
Vérifiez le port interne et l'état du service.

### Erreur 5 --- Quel nom placer après `http://` ?

Il faut utiliser le nom DNS du service sur le réseau Docker partagé.
Exemple :

``` yaml
services:
  frontend:
    container_name: tex-frontend
```

La cible recommandée dans Nginx est :

``` nginx
proxy_pass http://frontend:5173;
```

Le nom du service est `frontend`. Le nom de conteneur `tex-frontend`
n'est utilisable que s'il est bien résolu sur ce réseau (par exemple
comme alias réseau). Utiliser le nom de service Compose évite de
dépendre du `container_name`.

### Erreur 6 --- Les certificats disparaissaient pendant le déploiement `rsync`

La commande communiquée était de la forme :

``` bash
rsync -avzr --files-from=rsync-files-to-copy.txt <source> <destination>
```

Les options ont les rôles suivants :

-   `-a` : mode archive (récursivité, conservation de métadonnées, liens
    symboliques, etc.).
-   `-v` : sortie détaillée.
-   `-z` : compression pendant le transfert.
-   `-r` : copie récursive.
-   `--files-from=...` : limite les fichiers source à transférer à ceux
    listés dans le fichier.

**Cette commande, telle qu'elle a été communiquée, ne contient pas
`--delete`.** `--files-from` ne supprime pas à lui seul les fichiers
présents uniquement sur le serveur. Si des certificats disparaissent,
chercher une autre commande de déploiement qui utilise `--delete`, un
`rm`/`rm -rf`, un nettoyage du dossier de destination, ou une opération
qui remplace le répertoire.

La correction architecturale reste de conserver les certificats hors du
dossier applicatif synchronisé, dans `/etc/nginx/ssl/`, puis de les
monter en lecture seule dans Nginx.

## 9. Liste de vérification avant mise en production

-   [ ] Les enregistrements DNS Cloudflare pointent vers le bon VPS.
-   [ ] Le proxy Cloudflare est activé pour les noms concernés.
-   [ ] Le mode SSL/TLS Cloudflare est réglé sur **Full (strict)**.
-   [ ] Le certificat couvre les domaines frontend et API utilisés.
-   [ ] Le certificat et la clé privée existent dans `/etc/nginx/ssl/`
    sur le VPS.
-   [ ] La clé privée n'est pas dans Git ni dans le dossier synchronisé
    par le déploiement.
-   [ ] Le volume `/etc/nginx/ssl:/etc/nginx/ssl:ro` est monté dans
    Nginx.
-   [ ] Nginx et les services Tex partagent le réseau Docker externe.
-   [ ] Les noms de service Compose utilisés par Nginx sont exacts.
-   [ ] Le frontend est ciblé sur son port interne `5173`.
-   [ ] Le backend est ciblé sur son port interne `5500`.
-   [ ] Les fichiers `tex.conf` et autres configurations nécessaires
    sont bien montés.
-   [ ] `nginx -T` affiche les blocs `server` attendus.
-   [ ] `nginx -t` réussit.
-   [ ] Les tests de connectivité depuis le réseau Docker réussissent.
-   [ ] Les journaux Nginx ne montrent plus d'erreur de certificat ou
    d'upstream.
-   [ ] Les URL publiques frontend et API fonctionnent en HTTPS.

## 10. Principes à retenir

1.  **Un seul reverse proxy peut servir plusieurs applications et
    domaines.** Il suffit de déclarer des blocs `server` distincts et
    des upstreams distincts.
2.  **Les conteneurs doivent partager un réseau Docker** pour
    communiquer par nom de service.
3.  **Nginx doit utiliser le port interne du conteneur**, pas le port
    publié sur l'hôte.
4.  **Les certificats doivent être persistants et séparés du code
    applicatif.** Un déploiement de code ne doit pas pouvoir les
    effacer.
5.  **La configuration réellement chargée est celle visible dans
    `nginx -T`.** Le fichier présent sur l'hôte ne garantit pas qu'il
    est chargé dans le conteneur.
6.  **Tester avec `nginx -t` avant chaque reload.** En cas d'échec,
    corriger l'erreur avant de recharger.
7.  **Cloudflare Full (strict) et Origin CA** sécurisent la liaison
    Cloudflare--serveur d'origine ; l'Origin CA n'est pas un certificat
    public destiné aux navigateurs en accès direct.

------------------------------------------------------------------------

## Notes d'adaptation

Ce document reprend les éléments et erreurs observés pendant le
dépannage. Certains détails exacts des fichiers Compose initiaux (noms
de services, chemins de projet, image Nginx, variables d'environnement
et commandes complètes de déploiement) n'étaient pas tous disponibles.
Les exemples utilisent donc `frontend`, `backend`, `proxy-network` et
`backend-nginx-1` là où ils sont nécessaires ; adaptez-les aux noms
réels de vos fichiers. Ne remplacez pas la configuration des domaines
déjà en production : ajoutez les blocs Tex en conservant les
configurations existantes.