Pour configurer bind dans un conteneur docker, nous avons 3 fichiers importants que nous allons ajouter dans un dossier bind:
### named.conf (fichier de noms):
    options {
        listen-on-v6{any; };
        listen-on {any; };
 
        recursion no;
        allow-query {any;};
        allow-transfer {none;};
    };

On précise qu’on écoute toute les interfaces et ips (y compris l’ipv6).
On interdit la récursion
On accepte toute les requêtes
N’importe quel ip peut transférer (copier) les informations sur la zone.

    zone "m1-4.ephec-ti.be" {
        type master;
        file "/etc/bind/db.ephec-ti";
    };

On ajoute dans ce fichier la zone maître ‘m1-4.ephec-ti.be’ (on précise donc que c’est une zone maître) et on précise également son fichier de zone ‘/etc/bind/db.ephec-ti’.

###   db.ephec-ti (fichier de zone):
    $TTL    604800
    @       IN      SOA     ns.m1-4.ephec-ti.be. l.lombaert.students.ephec.be. (
                              3         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
    ;
    @       IN      NS      ns.m1-4.ephec-ti.be.
    ns      IN      A       176.96.231.205
    @       IN      A       176.96.231.205
    www     IN      CNAME   www.m1-4.ephec-ti.be.
    www     IN      A       176.96.231.205
            IN      MX      mail.m1-4.ephec-ti.be.
    mail    IN      A       176.96.231.204
    b2b     IN      A       176.96.231.204
    voip    IN      A       176.96.231.205

Le serveur DNS principal de notre domaine est ns.m1-4.ephec-ti.be, l'adresse mail de l’admin est l.lombaert@students.ephec.be. Le fichier contient des A pour les serveurs mail, web, b2b, voip et le ns (le seveur dns) qui renvoi vers les adresses ips des vps. Le record NS précise que le serveur ns.m1-4.ephec-ti.be est le serveur DNS principal de notre domaine. Le serveur mail (record MX) a comme nom mail.m1-4.ephec-ti.be, et le serveur web a comme alias (CNAME) www.m1-4.ephec-ti.be.

###  Dockerfile (fichier Docker):

    FROM ubuntu:18.04

On utilise la librairie ubuntu.

    RUN apt update && apt upgrade -y
    RUN apt install -y bind9 bind9utils bind9-doc dnsutils

 On télécharge les infos sur le package à partir d’internet et on fait une mise à jour de tous les packets. On installe ensuite bind9 (ainsi que la doc et les dépendances).

    EXPOSE 53/UDP
    EXPOSE 53/TCP

 on copie les deux fichiers importants ver /etc/bind: named.conf et db.ephec-ti. 

    CMD ["named", "-g"]

On lance ensuite la commande named -g

Installer docker sur notre vps (et donc sous ubuntu 18.04) 

    sudo apt install docker -ce 

On créer ensuite notre image ‘bind’

    sudo docker build bind . 

(. car on précise qu’elle doit se construire depuis le répertoire courant).
On peut ensuite créer le conteneur 

    sudo docker run -dp 53:53 bind. 

On remarque donc que notre conteneur est démarré, on remarque également que nos fichiers de config on été copié dans /etc/bind.
