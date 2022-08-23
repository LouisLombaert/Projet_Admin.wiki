# Identification des risques

* DNS poisoning : 

   Cette attaque consiste à faire entrer des informations incorrectes dans le cache DNS afin de rendre le serveur pirate légitime à la place du serveur original. Cette manœuvre permet au pirate de détourner les requêtes des utilisateurs sans que ceux-ci s'en rendre compte. Les objectifs de ce genre d'attaque sont multiples et varient de l'obtention des données sensibles des utilisateurs à l'infection par malware, la censure, etc.       

* DNS ID Spoofing : 
   
    Cette attaque consiste à être à sniffer les échanges réseaux de la cible afin de récupérer l'ID d'une requête DNS. Une fois cet ID obtenu, l'attaquant va pouvoir envoyer une réponse falsifié de la requête à la cible afin de le rediriger vers le site du pirate. Les objectifs de ce type d'attaque sont les mêmes que ceux du DNS poisoning. 

* Déni de service ou DoS : 
 
    Cette attaque consiste à envoyer une nombre conséquent de requête à un serveur DNS afin de le saturer. L'objectif étant de bloquer totalement l'accès au serveur DNS ou dans le meilleur des cas, rendre son trafic extrêmement lent. 

* Domaine fantôme : 
    
     Cette attaque consiste à demander aux résolveurs DNS de résoudre précisément des domaines fantômes irrésolvables. L'objectif est saturer l'utilisation des ressources du résolveur afin causer des défaillances et de réduire les performances du services DNS. 



# Contre-mesures contrant les risques identifiés

* DNS poisoning :
   
   1. Mettre régulièrement le programme à jour
   2. Réduire le temps TTL des requêtes DNS mis en cache
   3. Supprimer régulièrement les caches DNS des machines locales et des systèmes réseau
   4. Mettre en place DNSSEC afin de signer les zones des noms de domaine

* DNS ID Spoofing : 

   1. Mettre en place DNSSEC afin de crypter les échanges de requêtes DNS

* Déni de service ou DoS : 

   1. Mettre en place des serveurs secondaires offrant le même service pour supporter/remplacer le serveur primaire en cas de problèmes
   2. Mettre en place un serveur tampon pour filtrer et nettoyer le trafic pour éviter que les menaces atteignes le serveur primaire
   3. Mise en place d'un pare-feu pour reconnaître et arrêter les attaques DoS
   4. Autoriser l'accès au DNS uniquement aux les ordinateurs locaux 
  
* Domaine fantôme :
  
   1. Augmenter le nombre de clients récursifs 
   2. Restreindre les requêtes récursives pour chaque serveur, en plus de restreindre les requêtes par zone.

# Choix des contre-mesures et justification
## DNSSEC
Ce tuto se base sur [celui-ci](https://wiki.hutit.fr/capharnaum/bind-dnssec)
### Mise en place de rng-tools (optionnel) : 

L'outil n'est pas obligatoire mais il permet de gagner du temps lors de la génération des clés pour DNSSEC
1. Installation 
```bash
apt-get install rng-tools
```

2. Ajouter ceci dans le fichier `/etc/default/rng-tools`
```bash
HRNGDEVICE=/dev/urandom
RNGDOPTIONS="-W 80% -t 20"
```

3. Lancer le service
```bash
/etc/init.d/rng-tools start
```

### Mise en place du DNSSEC
NB : Remplacer la nom de zone m1-4.ephec-ti.be par le votre si vous modifier les configurations pour votre propre usage.

1. Génération de la clé KSK 
```bash
dnssec-keygen -f KSK -a RSASHA256 -b 2048 -n ZONE m1-4.ephec-ti.be
```

2. Génération de la clé ZSK
```bash
dnssec-keygen -a RSASHA256 -b 2048 -n ZONE m1-4.ephec-ti.be
```

3. Vérification des permissions sur les clés privées .private (`chmod 600`)
```bash
ls -la /etc/bind/keys
```

4. Importer les clés dans le fichier de zone
Dans le fichier de la zone m1-4.ephec-ti.be (`cd /etc/bind/db.ephec-ti`), ajouté ceci en dessous du champ SOA
```bash
$INCLUDE "/etc/bind/keys/Km1-4.ephec-ti.be.+008+15349.key" ;
$INCLUDE "/etc/bind/keys/Km1-4.ephec-ti.be.+008+32361.key" ;
```

5. Signer le fichier de zone
Rendez-vous dans le dossier contenant les clés (`cd /etc/bind/keys`) et tapez ceci pour créer un nouveau fichier de zone signé
```bash
dnssec-signzone -e20170320030000 -t -g -k Km1-4.ephec-ti.be.+008+15349.key -o m1-4.ephec-ti.be ../db.ephec-ti Km1-4.ephec-ti.be.+008+32361.key
```

6. Modification du fichier de zone et dernière vérification

* Dans le fichier named.conf (`/etc/bind/named.conf`), dans `zone "m1-4.ephec-ti.be" `, remplacer le ligne `file "/etc/bind/db.ephec-ti"` par ` file "/etc/bind/db.ephec-ti.signed"`  

* Vérifier également que `option` contient bien ceci 
```bash
dnssec-enable yes;
dnssec-validation yes;
dnssec-lookaside auto;
```

7. Redémarrer le service bind 
```bash 
systemctl restart bind9.service
```

8. Tester le fonctionnement du DNS
```
dig +short DNSKEY m1-4.ephec-ti.be
```


# Identification des risques résiduels 

* Ransomware
* Malware 
* Tunnel DNS
* Réflexion
* Fast Flux


# Sources 

https://blog.nameshield.com/fr/2017/09/06/3-attaques-dns-plus-communes-combattre/#

https://www.afnic.fr/wp-media/uploads/2021/01/DNS-types-dattaques-et-techniques-de-se%CC%81curisation.pdf

https://www.fortinet.com/resources/cyberglossary/dns-poisoning#:~:text=Domain%20Name%20System%20(DNS)%20poisoning,and%20%E2%80%9CDNS%20cache%20poisoning.%E2%80%9D

https://fr.wikipedia.org/wiki/Empoisonnement_du_cache_DNS

https://www.cloudflare.com/fr-fr/learning/dns/dns-cache-poisoning/

https://www.securiteinfo.com/attaques/hacking/dnsspoofing.shtml

https://www.oracle.com/fr/cloud/ddos-attaque-deni-distribue/

https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/

https://zmzme.com/fr/top-5-dns-attacks-how-do-you-reduce-its-effects/
