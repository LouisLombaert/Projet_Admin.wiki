# Organisation des configurations

Le service mail est séparé en 3 parties : 

### Postfix 

Ce service s'occupe du transfère des mails à l'aide du protocole SMTP. Les fichiers utilisés sont : 

* `main.cf` contenant la configuration général de Postfix
* `master.cf` contenant la configuration du programme principal de Postfix (principalement les règles relatives à des protocoles et les commandes à appliquer) 
* `mysql-virtual-mailbox-domains.cf` est le premier des 3 fichiers contant les instructions permettant à Postfix d'interagir avec MySQL
* `mysql-virtual-mailbox-maps.cf` est le second des 3 fichiers contant les instructions permettant à Postfix d'interagir avec à MySQL  
* `mysql-virtual-alias-maps.cf` est le dernier des 3 fichiers contant les instructions permettant à Postfix d'interagir avec à MySQL 

### Dovecot

Ce service s'occupe de la récupération en local des mails d'un utilisateur se trouvant sur un serveur à l'aide des protocoles POP et IMAP. Les fichiers utilisés sont : 

* `dovecot.conf`contenant la configuration général de Dovecot
* `conf.d` contenant des fichiers de configurations supplémentaires
* `dovecot-sql.conf.ext` permettant à Dovecot de se connecter à MySQL


### Base de donnée MySQL

Ce service contient différentes informations nécessaire au bon fonctionnement du service mail. Il contient 3 tables : 
* `virtual_domains` contenant la liste des domaines autorisés
* `virtual_users` contenant la liste des utilisateurs mail
* `virtual_aliases` contenant la liste des forwarding

# Modification du service

## Connection à la base de donnée MySQL

1. Entrer sur la base de donnée : `docker exec -it NOM_DOCKER mysql -u root -p`, NOM_DOCKER étant le nom de votre conteneur
2. Taper le mot de passe
3. Taper `USE NOM_DB;`, NOM_DB étant le nom du schéma contenant les tables servant au service mail
 
## Ajout d'un domaine 
```SQL
INSERT INTO 'virtual_domains' ('id', 'name')
VALUES ('ID_DOMAINE', 'NOM_DU_DOMAINE');
```
Par exemple : 
```SQL
INSERT INTO 'virtual_domains' ('id', 'name')
VALUES ('2', 'test.com');
```

## Suppression d'un domaine 
```SQL
DELETE FROM 'virtual_domains'
WHERE name='NOM_DU_DOMAINE';
```
Par exemple : 
```SQL
DELETE FROM 'virtual_domains'
WHERE name='test.com';
```

## Ajout d'un utilisateur
```SQL
INSERT INTO 'virtual_users' ('domain_id', 'password', 'email')
VALUES ('ID', 'MOT_DE_PASSE', 'NOM_UTILISATEUR@NOM_DOMAINE');
```
Par exemple : 
```SQL
INSERT INTO 'virtual_users' ('domain_id', 'password', 'email')
VALUES ('2', 'MotDePasseFort1234', 'arnaud@test.com');
```

## Suppression d'un utilisateur 
```SQL
DELETE FROM 'virtual_users'
WHERE email='EMAIL';
```
Par exemple : 
```SQL
DELETE FROM 'virtual_users'
WHERE email='arnaud@test.com';
```

## Ajout d'un alias ou forwarder
```SQL
INSERT INTO 'virtual_aliases' ('domain_id', 'source', 'destination')
VALUES('ID', 'EMAIL_REDIRIGE', 'EMAIL_DESTINATION');
```
Par exemple : 
```SQL
INSERT INTO 'virtual_aliases' ('domain_id', 'source', 'destination')
VALUES('2', 'arnaud@test.com', 'thomas@test.com');
```

## Suppression d'un alias ou forwarder 
```SQL
DELETE FROM 'virtual_aliases'
WHERE source='EMAIL1' AND destination='EMAIL2';
```
Par exemple : 
```SQL
DELETE FROM 'virtual_aliases'
WHERE source='arnaud@test.com' AND destination='thomas@test.com';
```

# Mise à jour de Postfix
1. Mettre à jour le conteneur ou la machine hôte : 
```bash
sudo apt update
sudo apt upgrade
```
2. Mettre à jour Postfix
```bash
sudo apt upgrade postfix postfix-mysql
```

# Mise à jour de Dovecot
1. Mettre à jour le conteneur ou la machine hôte : 
```bash
sudo apt update
sudo apt upgrade
```
2. Mettre à jour Dovecot
```bash
sudo apt upgrade dovecot-core dovecot-imapd dovecot-mysql dovecot-pop3d
```

# Mise à jour de MySQL
1. Mettre à jour le conteneur ou la machine hôte : 
```bash
sudo apt update
sudo apt upgrade
```
2. Mettre à jour MySQL
```bash
sudo apt upgrade mysql-server
```

# Troubleshouting

## Outils 

* Consulter les log. Ce sont les premiers fichiers à aller consulter afin de comprendre quel problème est survenu, où, quand et comment. Cette étape suffi dans la plupart du temps pour trouver un problème. Vous trouverez les logs de Postfix à `/var/log/postfix.log`, ceux de Dovecot à `/var/log/dovecot.log` et ceux de MySQL à  `/var/log/mysql.log`
* La commande `#mailq`permet de checker la file d'attente de Postfix
* Vérifier les connexions avec la commande `netstat`
* Vous pouvez connaitre l'état d'un service avec la commande `service NOM_SERVICE status`

## Erreurs fréquentes

* Le firewall bloque les ports du service mail
* Le service utilise le mauvais schéma de la base de donnée
* Fautes de frappes lors de l'ajout ou la suppression en base de donnée
* Un des 3 services ne tourne pas
