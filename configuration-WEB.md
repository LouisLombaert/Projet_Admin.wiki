# création du container

sudo docker pull ubuntu:latest  --> installe ubuntu

sudo docker run -dti -p 80:80 --name webtest ubuntu  --> cree un container et lie les ports nom webtest distributeur ubuntu

sudo docker exec -it webtest2 bash --> entrer dans le container

# création des fichiers html et conf

apt-get update  --> mettre a jour

apt-get install nano net-tools apache2

mkdir -p /var/www/www.m1-4.ephec-ti.be/publichtml

mkdir -p /var/www/b2b.m1-4.ephec-ti.be/publichtml

nano /var/www/www.m1-4.ephec-ti.be/publichtml/index.html --> copier coller la page html faite en amont

cp /var/www/www.m1-4.ephec-ti.be/publichtml/index.html /var/www/b2b.m1-4.ephec-ti.be/publichtml/index.html

nano /var/www/b2b.m1-4.ephec-ti.be/publichtml/index.html

cp etc/apache2/sites-avalaible/000-default.conf etc/apache2/sites-avalaible/www.m1-4.ephec-ti.be.conf

nano etc/apache2/sites-avalaible/www.m1-4.ephec-ti.be.conf --> voir fichier de conf

cp etc/apache2/sites-avalaible/000-default.conf etc/apache2/sites-avalaible/b2b.m1-4.ephec-ti.be.conf

nano etc/apache2/sites-avalaible/b2b.m1-4.ephec-ti.be.conf --> voir fichier de conf

a2ensite www.m1-4.ephec-ti.be.conf

a2ensite b2b.m1-4.ephec-ti.be.conf

a2dissite 000-default.conf

service apache2 reload

# fichier de conf ajouter au ficheier de conf initial d'apache (OOO-default.conf)

ServerName www.m1-4.ephec-ti.be

ServerAlias www.m1-4.ephec-ti.be.

DocumentRoot /var/www/www.m1-4.ephec-ti.be./publichtml

---------------------------------------

ServerName b2b.m1-4.ephec-ti.be

ServerAlias b2b.m1-4.ephec-ti.be.

DocumentRoot /var/www/b2b.m1-4.ephec-ti.be./publichtml

# problème rencontrer

La difficulté principale à été la coexistance de 2 sites sur le même container.

actuellement le site est accessible uniquement par IP, l'url ne fonctionne pas. le problème ne vient pas du DNS qui semble bien configurer. le problème viendrait peut etre du fichier de configuration dû à un fou autour des préfixes www et b2b.