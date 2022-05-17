# création du container

sudo docker pull ubuntu:latest  --> installe la dernière version de ubuntu

sudo docker run -dti -p 80:80 --name webcontainer ubuntu  --> cree un container et lie les ports, nom webcontainer, distributeur ubuntu

sudo docker exec -it webcontainer bash --> entrer dans le container

# création des fichiers html et conf

apt-get update  --> mettre a jour

apt-get install nano net-tools apache2  --> permet d'installer les outils nécessaire à la création ainsi qu'Apache, le service utilisé pour notre service.

mkdir -p /var/www/www.m1-4.ephec-ti.be/publichtml  --> ouvre le dossier dans lequel on mettra le site vitrine

mkdir -p /var/www/b2b.m1-4.ephec-ti.be/publichtml  --> pareil mais pour le B2B

nano /var/www/www.m1-4.ephec-ti.be/publichtml/index.html --> permet de créer la page web, copier coller la page html faite en amont

cp /var/www/www.m1-4.ephec-ti.be/publichtml/index.html /var/www/b2b.m1-4.ephec-ti.be/publichtml/index.html --> les pages étant similaire à peu de choses (situationnel) 

nano /var/www/b2b.m1-4.ephec-ti.be/publichtml/index.html  --> pour modifier la page B2B vu qu elle ne sont pas totalement similaire.

cp etc/apache2/sites-avalaible/000-default.conf etc/apache2/sites-avalaible/www.m1-4.ephec-ti.be.conf  --> permet de faire une copie du fichier par défaut d'apache que l'on completera afin de le lier à la bonne URL (voir dossier de config)

nano etc/apache2/sites-avalaible/www.m1-4.ephec-ti.be.conf --> voir fichier de conf pour les lignes à rajouter

cp etc/apache2/sites-avalaible/000-default.conf etc/apache2/sites-avalaible/b2b.m1-4.ephec-ti.be.conf  --> refait le même pour le site B2B

nano etc/apache2/sites-avalaible/b2b.m1-4.ephec-ti.be.conf --> voir fichier de conf pour les lignes à rajouter

a2ensite www.m1-4.ephec-ti.be.conf  --> permet d'activer l'exposition du fichier de configuration

a2ensite b2b.m1-4.ephec-ti.be.conf  --> le faire en double pour exposer celui des 2 sites

a2dissite 000-default.conf  --> permet de désactiver le fichier par défaut afin de ne pas avoir de conflit de priorité.

service apache2 reload/start  --> parfois à faire entre les "a2ensite" pour "mettre à jour" avec les bons fichier de configuration.

# fichier de conf ajouter au ficheier de conf initial d'apache (OOO-default.conf)

ServerName www.m1-4.ephec-ti.be  --> permet de mettre l'url désirée en exposition

ServerAlias www.m1-4.ephec-ti.be

DocumentRoot /var/www/www.m1-4.ephec-ti.be./publichtml  --> savoir quel dossier du container dois être "envoyé" à l'appel de l'URL

---------------------------------------

ServerName b2b.m1-4.ephec-ti.be

ServerAlias b2b.m1-4.ephec-ti.be

DocumentRoot /var/www/b2b.m1-4.ephec-ti.be./publichtml

# problème rencontrer

La difficulté principale à été la coexistance de 2 sites sur le même container.

actuellement le site est accessible uniquement par IP, l'url ne fonctionne pas sauf en la bypassant via le fichier host (problème provenant du DNS).