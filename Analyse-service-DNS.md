# Besoins techniques 
* On doit fournir un nom de domaine disponible depuis le réseau interne de l'entreprise et depuis Internet. Il nous faut donc un serveur SOA externe et un interne
* Un résolveur DNS interne doit être mis en place. A noter qu'un système de contrôle de flux est souhaité.

# Identification et comparaison des solutions possibles

1. BIND : système DNS très populaire, rapide et répandu. Il existe depuis 1986, est régulièrement mis à jour et dispose d'une documentation assez conséquente.

2. Microsoft DNS : système DNS de Microsoft, disponible uniquement sur des serveurs Windows. 

3. PowerDNS : système DNS rapide, sa principale différence est qu'il est capable de stocker ces records sur une base de données.

4. Unbound : système DNS récent conçu pour être rapide et léger. Sa configuration est simple et a été désigné pour supporter les features les plus récentes du DNS (IPV6, DNSSEC...)

5. Cisco Network Registrar : système DNS et DHCP de Cisco Network, sa dernière mise à jour date de 2016.


# Solution choisie et justification

Nous avons choisi de partir sur le système DNS BIND. En effet, il est régulièrement mis à jour limitant le nombre de failles de sécurité exploitables, il supporte beaucoup de features modernes telles que l'IPV6, le DNSSEC (pour la sécurité), le RNDC (mise à jour configuration à distance de manière sécurisée ...). Sa documentation est conséquente et complète et sa base d'utilisateurs est importante, ce qui permet de nous faciliter la vie en cas de problème. Et pour terminer, BIND est compatible avec Linux donc fonctionnera sur nos VPS et il dispose de licences assez permissives (BSD, MLP 2.0).

Nous listons également ci-dessous quelques raisons de pourquoi les autres solutions envisagées ont été écarté : 

* Microsoft DNS : ce système est propriétaire et ne tourne pas sur Linux.
* PowerDNS : sa principale différence ne nous intéresse pas dans le cadre de ce projet et il n'a pas de mention si oui ou non, il supporte l'IPV6
* Unbound : il ne permet pas d'être un SOA, nous obligeant à le coupler à un autre système DNS, ce qui risque de nous compliquer la tâche ou tout du moins, nous prendre plus de temps.
* Cisco Network Registrar : ce système est propriétaire, ne supporte pas DNSSEC et n'a plus eu de mise à jour depuis 2016.

# Eléments de configuration

* Installer BIND dans un container Docker 
* SOA externe : 
  - les ports 53 en UDP et TCP seront accessibles par tous 
  - il est autoritaire de la zone m1-4.ephec-ti.be.
  - il ne peut pas y avoir de récursion
  - il doit contenir les records pour les services www, b2b, mail, voidIP révoyer vers les bons containers Docker/ sur un autre VPS (si service sur un autre VPS)

* SOA interne : 
  - peut faire des récursions
  - forward les requêtes vers le résolveur interne 
  - autoritaire de la zone locale



 
