Le réseau interne est la partie du réseau sécurisée du réseau externe aussi appelé Trusted Zone. Cette place doit contenir les différents éléments qui n'ont pas besoin d'être utilisé par l'extèrieur. dans cette liste on retrouve:

- le SOA interne car seul les employés du batiment y ont accès (www.local.m1-4.ephec-ti.be)

- le résolveur pour les requêtes des employés

- la DB MySQL interrogée uniquement par les serveurs de l entreprise situés dans la DMZ

- le web interne car il n a pas besoin d interagir avec l extérieur

![image](https://user-images.githubusercontent.com/73338107/164981791-989b8226-3366-4592-9fbb-c574c91b368f.png)

# Identification et comparaison des solutions possibles

1. BIND : système DNS très populaire, rapide et répandu. Il existe depuis 1986, est régulièrement mis à jour et dispose d'une documentation assez conséquente.

2. Microsoft DNS : système DNS de Microsoft, disponible uniquement sur des serveurs Windows. 

3. PowerDNS : système DNS rapide, sa principale différence est qu'il est capable de stocker ces records sur une base de données.

4. Unbound : système DNS récent conçu pour être rapide et léger. Sa configuration est simple et a été désigné pour supporter les features les plus récentes du DNS (IPV6, DNSSEC...)

5. Cisco Network Registrar : système DNS et DHCP de Cisco Network, sa dernière mise à jour date de 2016.

# Solution choisie et justification

Nous avons choisi de partir sur bind concernant le SOA et le resolveur car c'est le même que choisi pour notre configuration DNS. L'analyse DNS https://github.com/LouisLombaert/Projet_Admin/wiki/Analyse-service-DNS offre plus de justification quand à ce choix

# Eléments de configuration

* Installer BIND dans un container Docker 
* SOA interne : 
  - peut faire des récursions
  - forward les requêtes vers le résolveur interne 
  - autoritaire de la zone locale
* resolver : 
  - doit gérer les requètes DNS des employés de l'entreprise
* DB : 
  - doit communiquer avec les 3 serveurs web (B2B vitrine et local)
* site interne : 
  - installation de apache
  - URL : www.local.m1-4.ephec-ti.be
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Configurer pour supporter le PHP (activer le module dédié)
  - Les fichiers partagés se trouvent dans /ver/www/html/interneWoody


