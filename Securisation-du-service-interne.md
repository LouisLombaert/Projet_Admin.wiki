# Risques de sécurité
Voici les différents risques de sécurité pour notre service interne:
* Attaques par injections (injection sql) ->  dans le cas ou un service intranet disposerait d’une db, exécuter des commandes sql sur la bdd ( comme pour le service web externe), il y a donc corruption des données dans celle-ci.
* DDOS: surcharge du trafic par l'envoi de trop nombreuses requêtes.
* PHISHING: inciter l’internaute à communiquer des informations personnelles (mot de passe). Dans notre cas, les potentiels pirates peuvent redirigés les employés vers d’autres sites,  en remplaçant des liens par exemple.
* Court-circuiter le dns interne, si le serveur n’a pas de fonction d’identification par rapport au clients.
* Compromission des systèmes de sécurités.
* …

# Contre-mesures
* Installer https: Certificat ssl/tls afin d’utiliser le cryptage pour l’authentification.
* Si il y a une base de données, il faut qu’elle soit accessible que par l’admin et le site web afin d’éviter les injections sql.
* Utilisation d’un pare-feu afin de bloquer le trafic anormal, et bloquer les attaques par déni de service (DDOS).

# Contre-mesures misent en places et configurations

## Mises en place de https
Contrairement à l’http (qui tourne sur le port 80), https tourne sur le port 443, ce qui veut dire que nous allons devoir redémarrer un conteneur web pour que le service soit accessible par le port 443 et par le port 80.
Pour cela, nous devons modifier le fichier docker-compose, et plus précisément le service web. A la ligne 30, dans “ports:”, en dessous de ‘8080:80’, il faut rajouter cette ligne:

    ports: 
        - “8080:80”
        - “443:443” # ligne à ajouter

Ensuite, il faut redémarrer le docker-compose:

    sudo docker-compose up -d


Afin de générer les certificats ssl et adapter les configurations, on va utiliser Certbot de let’s encrypt. Commençons par entrer dans le conteneur web:

    sudo docker exec -it web /bin/bash

Dans le conteneur du service web, Il faut activer le module ssh:  

    sudo a2enmod ssl -> activer ssl

Relancer apache:

    service apache2 restart

Installer Certbot:

    sudo apt install python3-certbot-apache

Installer les certificats et adapter les configuration pour que tous les noms de domaines. Certbot permet de faire cela en une seule commande.

    sudo certbot --apache

## Installer le par-feu:
Installer iptables (par-feu).Normalement iptables est installé par défaut sur les systèmes linux, cette commande permet de le vérifier ( et de l’installer si ce n’est pas le cas).

    sudo apt-get install iptables

### Autoriser le trafic sur des ports spécifiques:

* Autoriser le trafic http:

    sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT

* Autoriser le trafic https:

    sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT

* Autoriser le trafic ssh:

    sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

* Et refuser tout le trafic indésirable:

    sudo iptables -A INPUT -j DROP

Ces commandes permettent d'accéder à l’intranet qu’en https/http et en ssh pour faire de l'administration. Tous les autres types de trafics ne seront pas autorisés.


# Sources
https://clusif.fr/wp-content/uploads/2015/10/securiteintranet.pdf

https://docs.ovh.com/fr/dedicated/firewall-iptables/







