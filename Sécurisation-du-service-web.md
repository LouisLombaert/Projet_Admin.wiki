# risques pour le service web

Voici les différents risques de sécurité pour notre serveur web:
* Attaques par injections (injection sql) -> executer des commandes sql sur la bdd, il y a donc corruption des données dans celle-ci
* Cross-site scripting (XSS) -> envoi de code/script malveillant dans une entrée d’utilisateur
* DDOS -> surcharge du trafic afin de saturer le serveur.
* Bourrage d’identifiants -> accède aux comptes de l'utilisateur à l’aide d' identifiants compromis.
* Inclusion de fichiers à distance (RFI) -> inclusion d’un fichier distant du à l’absence de validation.
* Cross-Site Request Forgery (CSRF) -> forcer un utilisateur à faires des actions indésirables par le biais d’un lien dans un mail, …

# Contre-mesures afin de le sécuriser

* HTTPS -> certificat ssl/tls afin d’utiliser le cryptage pour l’authentification
* La bdd ne doit pas être accessible (sauf par le site web et l’admin). -> attaques par injections sql
* Utiliser un processus d'authentification fort (mot de passe fort) -> bourrage d’identifiant
* Installation d’un pare-feu -> protéger des attaques ddos, filtre le trafic en fonction des protocoles, port source/destination. Il limite également le nombre de requêtes par ip source.

# Choix des contre-mesures et justification

## 1 Mise en place de https
On va utiliser certbot de let’s encrypt

Il faut commencer par rentrer dans le conteneur du service web afin d’éditer la configuration:

    sudo docker exec -it webcontainer bash
    sudo a2enmod ssl -> activer le module ssh

Il faut ensuite relancer apache:

    service apache2 restart

Installer certbot:

   sudo apt install python3-certbot-apache
Il faut ensuite générer les certificats et adapter les configurations d’apache pour tout les noms de domaine. Grâce à certbot, ceci est rendu possible par une seule commade:

    sudo certbot --apache

Pour que notre site marche en https, il faut stopper notre conteneur afin d’en démarrer un autre (qui sera une copie de nôtre ancien conteneur) non plus seulement sur le port 80 mais sur le port 80 et 443.

    sudo docker stop webcontainer -> arrêter le conteneur 
    sudo docker commit webcontainer web_image -> faire une copie du conteneur dans une nouvelle image
    sudo docker run -p 80:80 -p 443:443 -td web_image -> démarer un nouveau conteneur sur base de notre nouvelle image sur les ports 80 et 443
    sudo docker ps -> afin de connaitre le nom du conteneur nouvellement créé
    sudo docker exec -it <nom_du_conteneur> bash -> entrer dans le conteneur
    service apache2 reload -> relancer le service apache2 sur le nouveau conteneur 

Pour tester: taper l’url du site ([www.m1-4.ephec-ti.be](http://www.m1-4.ephec-ti.be/) ou b2b[.m1-4.ephec-ti.be](http://www.m1-4.ephec-ti.be/)) dans la barre de recherche d’un navigateur, vérifier qu'on accède bien au site et que celui-ci est en https.

# Source:

https://yeswedev.bzh/blog/integrer-la-securite-des-applications-web-dans-la-demarche-de-developpement

https://www.globalsign.com/fr/blog/les-plus-grandes-menaces-pour-la-securite-web-surveiller-en-2021#:~:text=Les%20principaux%20vecteurs%20d'attaque,serveurs%20contre%20ces%20deux%20vecteurs

https://owasp.org/www-community/attacks/csrf

https://www.ionos.fr/digitalguide/serveur/know-how/load-balancer-repartition-de-charge-sur-un-serveur/

https://www.ssi.gouv.fr/uploads/2015/03/NP_Guide_DDoS.pdf

https://www.sslmarket.fr/ssl/help-installation-de-certificat-ssl-sur-le-serveur-apache/

[https://www.informatiweb-pro.net/admin-systeme/linux/ubuntu-securiser-son-serveur-web-apache-https.html#:~:text=Pour%20s%C3%A9curit%20votre%20 serveur%20web,%22 ssl%22%20 d'Apache.&text=Puis%2C%20 ajoutez%20les%20 lignes%20%22 SSLEngine,vous%20 avez%20cr%C3%A9er%20 le%20 certificat.](https://www.informatiweb-pro.net/admin-systeme/linux/ubuntu-securiser-son-serveur-web-apache-https.html#:~:text=Pour%20s%C3%A9curiser%20votre%20serveur%20web,%22ssl%22%20d'Apache.&text=Puis%2C%20ajoutez%20les%20lignes%20%22SSLEngine,vous%20avez%20cr%C3%A9er%20le%20certificat)

https://httpd.apache.org/docs/2.4/fr/mod/core.html


