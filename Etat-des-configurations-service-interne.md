Nous devons configurer trois serveurs pour la zone interne: le serveur de nom (SOA) pour lequel il faut configurer deux fichier: named.conf et db.local.ephec-ti.be, le résolveur (fichier named.conf) et le serveur web.

## SOA: 
### named.conf

    options {
   
        listen-on-v6{any; };
        listen-on {any; };
 
       recursion yes;
       allow-query {
           192.168.1.0/24;
           192.168.1.0/27;
           192.168.1.32/27;
           192.168.1.64/27;
           192.168.1.128/27;
           192.168.1.96/27;
           192.168.1.160/27;
 
 
       };
       allow-transfer {none;};
    };

Ici, on ajoute ces options. On écoute sur toutes les interfaces et ips (listen-on) (ipv4 comme ipv6). Contrairement au soa externe, on autorise la récursion (car les requettes sont relayés par le résolveur) On autorise les requêtes venant des sous-réseaux de notre réseau interne. L'option "allow-query" précise tout nos sous réseaux. Si l'on veut ajouter/modifier/supprimer un des sous réseaux (modifier son adresse ip) il est important de la modifier. 

    zone "local.m1-4.ephec-ti.be" {
       type master;
       file "/etc/bind/db.local.ephec-ti";
    };

On définit la zone maitre (master): "local.m1-4.ephec-ti.be". On précise le fichier de zone: "/etc/bind/db.local.ephec-ti".








### db.local.ephec-ti.be

    $ORIGIN local.m1-4.ephec-ti.be
    $TTL    604800
    @       IN      SOA     ns.local.m1-4.ephec-ti.be. l.lombaert.students.ephec.be. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
    ;
    @       IN      NS      ns.local.m1-4.ephec-ti.be.
    ns      IN      A       176.96.231.205
    www     IN      A       176.96.231.205
    web     IN      CNAME   www
    intranet  IN    CNAME   www


Notre domaine est: local.m1-4.ephec-ti.be, l'adresse mail de l’admin est [l.lombaert@students.ephec.be](mailto:l.lombaert@students.ephec.be).
Nous définissons deux record (obligatoiresl) pour notre ns, + un record A pour le serveur web + 2 CNAME vers ce même serveur (web et intranet). On peut modifier ce fichier si on est amener à modifier la structure de notre réseaux interne (les adresses ips des serveurs web, ...). Le serial doit être incrémenté à chaque modification du fichier. 





## Resolveur
    options {
   
             listen-on-v6{any; };
             listen-on {any;};
      
 
              recursion yes;
              allow-recursion{
                  192.168.1.0/24;
                  192.168.1.0/27;  ;direction
                  192.168.1.32/27;  ;commerciaux
                  192.168.1.64/27;  ; compta
                  192.168.1.128/27;  ;atelier
                  192.168.1.160/27;  ;secrétaire
                  192.168.1.96/27;   ; hangar
                  127.0.0.1/32:
              }
              forwarders{
                   8.8.8.8;
              }
              allow-transfer {none;};
     };
   

Modification par rapport au SOA: on forward les requêtes lorsque la résolution à échouer (ligne “forwarders: {8.8.8.8}”). Pour le reste, la configuration est identique à celle du SOA.


    zone "local.m1-4.ephec-ti.be" {
        type forward;
        forwarders {176.69.231.205; };
        forward only;
    };
 
    zone "m1-4.ephec-ti.be" {
        type forward;
        forwarders {176.96.231.205; };
        forward only;
    };
 


Deux zone forward: la zone interne (redirigée vers le soa interne) et la zone externe (redirigée vers le soa externe). Si notre nom de domaine est modifié, le nom de la zone change également, il faut donc modifier la nom des zones dans le résolveur (également dans le soa).



## config web:
    <VirtualHost *:80>
 
        ServerAdmin webmaster@localhost
        ServerName www.local.m1-4.ephec-ti.be
        ServerAlias www.local.m1-4.ephec-ti.be
        DocumentRoot /var/www/html
 
 
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
 
 

Deux lignes importante que nous avons ajoutés: ServeurName (le nom du serveur), DocumentRoot (le dossier du container qui doit être "envoyé" à l'appel de l'URL). Notre serveur à comme nom www.local.m1-4.ephec-ti.be. les logs sont également précisés. Il est également possible de donner un alias au serveur (ServerAlias).

Fichier docker compose:
    version: "3.9"  # optional since v1.27.0
    services:
 
      dns:
        build:
          context: ./dns
          dockerfile: Dockerfile
        ports:
          - "53:53/tcp"
          - "53:53/udp"
        volumes:
          - ./dns/named.conf.local:/etc/bind/named.cond.local
          - ./dns/db.local.ephec-ti:/etc/bind/db.local.ephec-ti
        container_name: dns_soa
 
      resolver:
        build:
          context: ./dns_resolv
          dockerfile: Dockerfile
        volumes:
         - ./dns_resolv/named.conf:/etc/bind/named.conf
        container_name: dns_resolv
 
       web:
         build:
          context: ./web
          dockerfile: Dockerfile
       ports:
          - "8080:80"
        volumes:
          - ./web/intranet.conf:/etc/apache2/sites-available/intranet.conf
          - ./web/index.html:/var/www/html/index.html
        container_name: web
 
 
 
 
      direction:
        build:
          context: ./user/direction
          dockerfile: Dockerfile
        networks:
           direction_network:
             ipv4_address: 192.168.1.2
        container_name: direction
 
      commerciaux:
        build:
          context: ./user/commerciaux
          dockerfile: Dockerfile
        networks:
          network_commerciaux:
            ipv4_address: 192.168.1.34
        container_name: commerciaux
 
      compta:
        build:
          context: ./user/compta
          dockerfile: Dockerfile
        networks:
          network_compta:
             ipv4_address: 192.168.1.66
         container_name: compta
 
      atelier:
        build:
          context: ./user/atelier
          dockerfile: Dockerfile
        networks:
          network_atelier:
            ipv4_address: 192.168.1.130
        container_name: atelier
   
      hangar:
         build:
           context: ./user/hangar
          dockerfile: Dockerfile
        networks:
           network_hangar:
            ipv4_address: 192.168.1.98
         container_name: hangar
 
      secretariat:
        build:
          context: ./user/secrétaire
          dockerfile: Dockerfile
        networks:
          network_secretaire:
            ipv4_address: 192.168.1.162
         container_name: secretariat
 
    networks:
      local_network:
        ipam:
          driver: default
          config:
            - subnet: 192.168.0.0/24
              gateway: 192.168.0.1
 
       direction_network:
        ipam:
          driver: default
          config:
            - subnet: 192.168.1.0/27
              gateway: 192.168.1.1
 
       network_commerciaux:
        ipam:
          driver: default
          config:
             - subnet: 192.168.1.32/27
              gateway: 192.168.1.33
 
      network_compta:
        ipam:
          driver: default
          config:
            - subnet: 192.168.1.64/27
              gateway: 192.168.1.65
 
      network_atelier:
        ipam:
          driver: default
          config:
             - subnet: 192.168.1.128/27
               gateway: 192.168.1.129
      network_hangar:
        ipam:
          driver: default
          config:
            - subnet: 192.168.1.96/27
              gateway: 192.168.1.97
      network_secretaire:
        ipam:
          driver: default
          config:
            - subnet: 192.168.1.160/27
              gateway: 192.168.1.161

Pour chaque service, on précise le dossier du service, les fichiers de configuration ainsi que le Dockerfile. On donne également un nom au conteneur qui sera créé. On définit également tous les sous-réseau, et on leur attribue à chacun un Dockerfile. Si on modifie l'addresse ip d'un des sous-réseaux, il faut le modifier dans le fichier docker-compose.

### Commandes:

Installer docker-compose:

        sudo apt install docker-compose

lancer le fichier docker-compose et les conteneurs:

	docker-compose up -d

entrer dans un des conteneurs représentant un sous-réseau:

	docker exec -it <conteneur>