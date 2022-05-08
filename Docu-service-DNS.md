Les configurations de bind sont réparties dans 2 fichiers importants:

## /etc/bind/named.conf
C’est le fichier de configuration principal de notre serveur dns. On peut changer les options dans option{...}, par exemple autoriser la récursion  (recurion no -> recursion yes), écouter seulement sur une certaine ip (listen-on {any; } -> listen-on {...;}). on définit notre zone “m1-4.ephec-ti.be”, le fichier de zone est précisé ainsi que son Type (ici master). voici la liste des différents type de zone:
- Master: le serveur fait autorité de la zone 
- Slave -> copie d’une zone master
- Stub: comme esclave mais réplique uniquement les records ns de la zone 
- Forward: redirige les requêtes vers un autre serveur
- Hint: ensemble général des serveurs de nom racine)

### Erreur fréquente:
Attention à bien mettre le bon fichier dans la zone correspondante. Changer le type en fonction du rôle du serveur (forwarder -> type: forward, …).

## /etc/bind/db.ephec-ti
Attention à chaque modification de ce fichier, il faut incrémenter (de un) le serial !
Le TTL indique le temps de mise en cache les records peuvent être mis en cache. Si on ne veut pas qu’ils soient mis en cache -> on le définit à 0.
Si on veut changer l’ip d’un de nos serveurs: modifier les records A.
Les services dns, mail, web, b2b, voip ont tous un record A pointant vers l’adresse ipv4 du vps correspondant. Il y a également un record CNAME:  le serveur web a comme alias ‘www’. 

### Erreurs fréquentes: 
Le FQDN de notre serveur (nom_du_serveur.domaine.) doit se terminer par un point !
! A l’inverse, pas de point pour les noms d'hôtes !
Pas oublier d’incrémenter le serial
Il faut un record NS avec le fqdn de notre serveur + un record A avec l’adresse ip de celui-ci.

## Commande pour vérifier le bon fonctionnement:
- named-checkonf -z -> vérifier le fichier de zone
- dig <nom du domaine> -> voir si le domaine est joignable



