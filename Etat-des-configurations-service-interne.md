## SOA: 
### named.conf

    options {
   
        listen-on-v6{any; };
        listen-on {any; };
 
       recursion yes;
       allow-query {
           ;;176.96.231.205; ;; juste résolveur ? ou bien uniquement trusted zone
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

Ici, on ajoute ces options. contrairement au soa externe, on autorise la récursion (car les requettes sont relayés par le résolveur) On autorise les requêtes venant des sous-réseaux de notre réseau interne. 

    zone "local.m1-4.ephec-ti.be" {
       type master;
       file "/etc/bind/db.local.ephec-ti";
    };

On définit la zone maitre et on précise le fichier de zone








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


Notre domaine est: local.m1-4.ephec-ti.be
Nous définissons deux record (obligatoiresl) pour notre ns, + un record A pour le serveur web + 2 CNAME vers ce même serveur (web et intranet)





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
       
                  ;176.96.231.205; ;;?
                 ;; secretaire ?
              }
              allow-transfer {none;};
     };
   

ici on forward les requêtes lorsque la résolution à échouer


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
 


Deux zone forward: la zone interne (redirigée vers le soa interne) et la zone externe (redirigée vers le soa externe).



## config web:
    <VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com
 
        ServerAdmin webmaster@localhost
        ServerName www.local.m1-4.ephec-ti.be
        ServerAlias www.local.m1-4.ephec-ti.be
        DocumentRoot /var/www/html
 
        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn
 
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
 
        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
    </VirtualHost>
 
    # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
 

Notre serveur à comme nom www.local.m1-4.ephec-ti.be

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

Pour chaque service, on précise le dossier du service, les fichiers de configuration ainsi que le Dockerfile. On donne également un nom au conteneur qui sera créé. On définit également tous les sous-réseau, et on leur attribue à chacun un Dockerfile.

Commandes:
lancer le fichier docker-compose et les conteneurs:

	docker-compose up -d

entrer dans un des conteneurs représentant un sous-réseau:

	docker exec -it <conteneur>