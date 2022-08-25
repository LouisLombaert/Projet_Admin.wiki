# Fichiers de configurations:
Chacun de nos sites (www et b2b) à une page d'accueil index[.html](http://www.html/). Ces deux pages html sont les pages d'accueils de nos sites et sont contenus dans deux fichiers: /var/www/[www.m1-4.ephec-ti.be/publichtml/index.html](http://www.m1-4.ephec-ti.be/publichtml/index.html) pour le www et /var/www/b2b.m1-4.ephec-ti.be/publichtml/index.html pour le b2b Les fichiers de configuration sont contenus dans le fichier suivant: /etc/apach2/sites-available.   Dans ce dossier, il y a deux fichiers importants: b2b.m1-4.ephec-ti.be.conf et [www.m1-4.ephec-ti.be.conf](http://www.m1-4.ephec-ti.be.conf/).

## [www.m1-4.ephec-ti.be.conf](http://www.m1-4.ephec-ti.be.conf/):

    ServerAdmin webmaster@localhost -> ici on à l'adresse de l’administrateur du réseau, changer si l’admin devait changer 
    ServerName www.m1-4.ephec-ti.be -> le nom du serveur
    ServerAlias www.m1-4.ephec-ti.be -> possibilité de mettre un alias à notre serveur
    DocumentRoot /var/www/www.m1-4.ephec-ti.be./publichtml -> l’endroit où se trouve la page html

## b2b.m1-4.ephec-ti.be.conf:

Ce fichier est très similaire à [www.m1-4.ephec-ti.conf](http://www.m1-4.ephec-ti.conf/). Les seuls changements sont qu’il faut changer le nom du serveur et son alias par b2b.m1-4.ephec-ti.be. Le dossier dans lequel se trouve la page html est /var/www/b2b.m1-4.ephec-ti.be/publichtml

## Ajouter un sites web sur le serveur

Avant d’éditer le serveur web, il faut rentrer dans le conteneur:

    sudo docker exec -it webcontainer bash

Si, pour un quelconque raison, on vient à devoir recréer un site, voici les instructions:
Pour ajouter un nouveau site, il faut donc ajouter une/plusieurs page(s) web(s). Il faudra créer une page index.html qui servira d'accueil. Les pages webs seront contenus dans un nouveau dossier qu’il faudra donc créer: /var/www/*le_nom_du_site*/publichtml
Le nom du site doit être dans le domaine m1-4.ephec-ti.be.
Ensuite, créer le fichier de configuration du site dans le dossier /etc/apache2/sites-available.

    cd /etc/apache2/sites-available -> se déplacer vers le dossier
    cp 000-default.conf *nom_du_site*.conf -> copier la config par défaut dans le fichier de configuration. 
    nano *nom_du_site*.conf -> éditer la configuration

Vous pouvez éditer les configuration afin de changer les lignes suivantes:

    ServerName … -> le nom du site (ex: www.m1-4.ephec-ti.be)
    ServerAlias … ->  un alias, si pas besoin, mettre le nom du site
    DocumentRoot … -> le dossier où se trouve les pages html (dossier racine)

Un fois les configuration terminés, il faut exposer le fichier de configuration

    a2ensite b2b.m1-4.ephec-ti.be.conf

# modifier un site web

## ajouter des pages à notre site:

Pour cela, il faut aller dans le dossier racine et y ajouter les pages html. Il est donc nécessaire de maîtriser le html. Si vous souhaitez modifier le contenu du site, il faut modifier les pages html

## Ajouter un alias:

modifier la ligne ServerAlias dans le fichier de configuration

# supprimer un site web 

supprimer le dossier racine et le fichier de configuration

    a2dissite *nom du site* -> supprimer le site

# Troubleshooting
Vous pouvez consulter les logs en cas de dysfonctionnement du site. 

    cat /var/log/apache2/error.log
tester les sites 
taper dans un navigateur: -[www.m1-4.ephec-ti.be](http://www.m1-4.ephec-ti.be/)
				b2b.m1-4.ephec-ti.be

# Maintenance

Entrer dans le conteneur web: 

    docker exec -it webcontainer bash

Pour toutes modifications des configurations, il faudra relancer le serveur apache une fois celles-ci terminées.

    service apache2 reload

# Erreurs fréquentes

Désactiver le fichier de configuration par défaut afin d’éviter les conflits

    a2dissite 000-default.conf

Il est courant de recevoir une erreur 403 si aucune page index.html/index.php n’a été créée. Il faut donc obligatoirement une page intitulée index.html/index.php pour chaque site.


