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

# Identification des risques résiduels 

* Ransomware
* Malware 
* Tunnel DNS
* Réflexion
* Fast Flux

# Choix des contre-mesures et justification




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
