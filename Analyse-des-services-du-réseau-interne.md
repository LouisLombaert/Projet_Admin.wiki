Le réseau interne est la partie du réseau sécurisée du réseau externe aussi appelé Trusted Zone. Cette place doit contenir les différents éléments qui n'ont pas besoin d'être utilisé par l'extèrieur. dans cette liste on retrouve:

- le SOA interne car seul les employés du batiment y ont accès (www.local.m1-4.ephec-ti.be) (port 8001)

- le résolveur pour les requêtes des employés (port 53)

- la DB MySQL interrogée uniquement par les serveurs de l entreprise situés dans la DMZ (port 3306)

- le web interne car il n a pas besoin d interagir avec l extérieur (port 80 443)


# Identification et comparaison des solutions possibles

1. BIND : système DNS très populaire, rapide et répandu. Il existe depuis 1986, est régulièrement mis à jour et dispose d'une documentation assez conséquente.

2. Microsoft DNS : système DNS de Microsoft, disponible uniquement sur des serveurs Windows. 

3. PowerDNS : système DNS rapide, sa principale différence est qu'il est capable de stocker ces records sur une base de données.

4. Unbound : système DNS récent conçu pour être rapide et léger. Sa configuration est simple et a été désigné pour supporter les features les plus récentes du DNS (IPV6, DNSSEC...)

5. Cisco Network Registrar : système DNS et DHCP de Cisco Network, sa dernière mise à jour date de 2016.

# Solution choisie et justification

Pour le résolveur et le SOA interne, nous avons choisi de partir sur le service BIND. En effet, il est régulièrement mis à jour limitant le nombre de failles de sécurité exploitables, il supporte beaucoup de features modernes telles que l'IPV6, le DNSSEC (pour la sécurité), le RNDC (mise à jour configuration à distance de manière sécurisée ...). Sa documentation est conséquente et complète et sa base d'utilisateurs est importante, ce qui permet de nous faciliter la vie en cas de problème. Et pour terminer, BIND est compatible avec Linux donc fonctionnera sur nos VPS et il dispose de licences assez permissives (BSD, MLP 2.0).

Nous listons également ci-dessous quelques raisons de pourquoi les autres solutions envisagées ont été écarté : 

* Microsoft DNS : ce système est propriétaire et ne tourne pas sur Linux.
* PowerDNS : sa principale différence ne nous intéresse pas dans le cadre de ce projet et il n'a pas de mention si oui ou non, il supporte l'IPV6
* Unbound : il ne permet pas d'être un SOA, or notre système interne en possède un.
* Cisco Network Registrar : ce système est propriétaire, ne supporte pas DNSSEC et n'a plus eu de mise à jour depuis 2016.

Pour la DB SQL le choix obligatoire est MYSQL imposé par le site B2B et interne. Il a l avantage d'être compatible avec du PHP, d'être populaire et open source ce qui le rend très bien documenté. il fonctionne sous linux et windows donc marche sur nos VPS. Nous l'avons également plus pris en main que les autres.

Quelques autres solutions:

* MariaDB: peu de mises a jour.
* Oracle: cout élevé, versions gratuites peu interessantes, difficile a prendre en main.
* PostgreSQLName: mauvaise documentation, difficile pour des débutants tel que nous.
* MongoDB: choix le plus pertinent, ses défauts résident dans la consommation et la tradction en d autres languages ce qui nous impacte peu. mais MySQL à été gardé par choix de confort. 


Pour ce qui concerne le site interne, nous avons choisi de partir sue le service web Apache. Il est régulièrement mis à jour ; il est open source, ce qui ; il est compatible avec Linux donc fonctionnera sur nos VPS ; son support et sa documentation sont conséquents et il supporte le PHP. Pour terminer, ce choix a été fait car nous nous sommes déjà familiarisé avec Apache durant le quadri 1. 

Ci-dessous quelques raisons de pourquoi les autres solutions envisagées ont été écarté:

* IIS : ce service est propriétaire et ne tourne pas sur Linux.
* Nginx : il n'est pas possible d'intégrer de module PHP directement et nécessite d'utiliser l'aspect reverse proxy du service pour cela, ce qui complique la configuration en général. 
* Google web service : ce service est propriétaire.


# Eléments de configuration

chaque élément est dans son propre container.

* SOA interne : 
  - installation de BIND
  - peut faire des récursions
  - forward les requêtes vers le résolveur interne 
  - configurer: fichier de zone (mettre le nom de la zone a savoir trusted zone et le type) et named.conf pour qu ils contiennent les records.
* resolver : 
  - installation de BIND
  - écoute le SOA interne sur le port 8001 du container du SOA
  - doit gérer les requètes DNS des employés de l'entreprise
  - ecoute les requètes sur le port 53.
* DB : 
  - doit communiquer avec les 3 serveurs web (B2B vitrine et local)
  - installer mysql sur docker via : docker pull mysql; docker run -d --name mysql-server -p 3306:3306 -e "MYSQL_ROOT_PASSWORD=..." mysql;
* site interne : 
  - installation de apache
  - URL : www.local.m1-4.ephec-ti.be
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Configurer pour supporter le PHP (activer le module dédié)
  - Les fichiers partagés se trouvent dans /ver/www/html/interneWoody


