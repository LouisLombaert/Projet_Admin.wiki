Les configurations de bind sont réparties dans 2 fichiers importants:

## /etc/bind/named.conf
C’est le fichier de configuration principal de notre serveur dns. On y définit la zone m1_4.ephec-ti.be. (On peut changer les options dans option{...}, par exemple autoriser la récursion  (recurion no -> recursion yes), écouter seulement sur une certaine ip (listen-on {any; } -> listen-on {...;}). On définit notre zone “m1-4.ephec-ti.be”, le fichier de zone est précisé ainsi que son Type (ici master).



## /etc/bind/db.ephec-ti
Fichier contenant les ressources records de la zone.
Attention à chaque modification de ce fichier, il faut incrémenter (de un) le serial !
Le TTL indique le temps de mise en cache les records peuvent être mis en cache. Si on ne veut pas qu’ils soient mis en cache -> on le définit à 0.
Si on veut changer l’ip d’un de nos serveurs: modifier les records A.
Le nom du serveur mail est précisé par le record MX.

Les services dns, mail, web, b2b, voip ont tous un record A pointant vers l’adresse ipv4 du vps correspondant. Il y a également un record CNAME:  le serveur web a comme alias ‘www’.

## Ajouter une zone
Exemple de déclaration d’une nouvelle zone (dans named.conf):

    zone “exemple.com”   IN{
       type master;
       file “/etc/bind/db.example.com”
    }

exemple.com est le nom de notre zone 
Ici le type de la zone est master, voici la description des différents types de zones possible:
Master: le serveur fait autorité de la zone 
Slave : copie d’une zone master
Stub: comme esclave mais réplique uniquement les records ns de la zone 
Forward: redirige les requêtes vers un autre serveur
Hint: ensemble général des serveurs de nom racine.
Il faut préciser le chemin d'accès du fichier de zone dans file.

Il nous faudra également créer un fichier de zone contenant les ressources records pour nos serveurs.

    $TTL    604800
    @       IN      SOA     ns.exemple.com exemple.com. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
    ;
            IN      NS      ns.exemple.com      ;nom de notre name server
    ns      IN      A       176.96.231.205       ;addresse du name server

Ceci est un fichier de zone minimaliste, les records NS et A (pointant vers notre name server) sont obligatoires. On peut ensuite rajouter les records en fonction des serveurs présents dans la zone. Attention, à chaque modification, il faut incrémenter le Sérial de 1.

## Ajouter un serveur dans la zone

Dans db4.ephec-ti:
Si on veut ajouter un serveur dans notre zone, on ajoute au moins un record A (ou AAAA si ipv6), éventuellement un CNAME si on veut lui donner un alias.

    server1         A         10.1.2.5       //on ajoute le serveur server1 avec l’addresse IP                                                                                                                                                          
                                                    //10.1.2.5 -> joignable via server1.m1-4.ephec-ti.be
    alias             CNAME server1     //alias est un CNAME de serveur1-> joignable via l'adresse alias.m1-4.ephec-ti.be

    server1         AAAA  2001:db8::3     //exemple d'adresse ipv6 pour le serveur1

## Ajouter/changer un serveur mail

il faut modifier/ajouter un record MX avec le nouveau nom de ce serveur mail.

      IN      MX    10   mail.m1-a.ephec-ti.be
      IN      MX    20  mail2.m1-4.ephec-ti.be

Ici, on ajoute le serveur mail2. Les nombres 10 et 20 indiquent la préférence, ici, le serveur mail est préféré au serveur mail2 lors de la réception de courriers électroniques.

## Ajouter un alias à un serveur

Ajouter un record CNAME pointant vers le nom du serveur

    alias             CNAME server1     //alias est un CNAME de serveur1-> joignable via l'adresse alias.m1-4.ephec-ti.be

## Supprimer un alias à un serveur

Supprimer un record CNAME implique qu’il ne sera plus joignable par cette alias. On doit donc enlever ce record pour que le CNAME du serveur n’existe plus.

## Mise à jour bind

instaler la dernière version de bind9:

    yum install -y bind*

Dans named.conf, dans option, vérifier si cette ligne existe:

    dns-sec validation auto; 

Redémarrer bind9: 

    sudo service bind9 restart

## Troubleshooting

Vous pouvez tester la disponibilité du serveur grâce à cette commande:

    dig @DNS_SERVER_IP HOSTNAME ou bien nslookup HOSTNAME DNS_SERVER_IP

tester la syntaxe:

    named-checkconf /etc/bind/named.conf -> tester named.conf
    named-checkzone ZONE ZONE_FILE  -> tester fichier de zone


Utiliser wireshark pour vérifier le trafic réseau et donc que bind renvoi les bonnes info.
Consulter les log: /var/log/syslog.
logs docker:

    docker logs <id du conteneur> -> retrouver l’id du conteneur: sudo docker ps

Si vous utiliser docker: n'hésitez pas à redémarrer votre conteneur:

   docker restart <id du conteneur>

Recréer votre image (depuis le répertoire où se situent les fichiers de config) puis un conteneur: [lien vers état config](https://github.com/LouisLombaert/Projet_Admin/wiki/Etat-des-configurations-du-service-dns#Dockerfile)

## Erreurs Fréquentes

### named.conf:
Attention à bien mettre le bon fichier dans la zone correspondante. Changer le type en fonction du rôle du serveur (forwarder -> type: forward, …)

### db-4.ephec-ti:
Le FQDN de notre serveur (nom_du_serveur.domaine.) doit se terminer par un point !
! A l’inverse, pas de point pour les noms d'hôtes !
Pas oublier d’incrémenter le serial
Il faut un record ns avec le fqdn de notre serveur + un record A avec l’adresse ip de celui-ci.














