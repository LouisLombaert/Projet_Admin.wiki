# Différents éléments du réseau

## éléments existants 

direction: 1 PC fixe, 1 téléphone fixe, 1 téléphone mobile, 1 PC mobile

la compta (x2): 1 téléphone fixe, 1 PC fixe

atelier: 1 téléphone fixe, 1 PC fixe

hangar: 1 téléphone fixe, 1 PC fixe

coté serveur: voidIP, Mail, B2B, vitrine, SOA externe, Résolveur, SOA interne, DB

## éléments à rajouter

5 SL2 à rajouter entre le firewall et: la dwz et la trusted zone (coté serveur), la direction, la compta, le hangar et l'atelier.

# solution proposée

Les différents groupes de l'entreprises sont séparées en Vlan (direction, compta, commerciaux, hangar et atelier).

Des switchlayer 2 (5) séparent les différents éléments selon les Vlan auxquels ils appartiennent.

Les services DNS externes, mail, voidIP, B2B et vitrine sont accessible de l'extérieur et sont donc mis dans la DMZ.

Les services DNS internes et résolveurs se limitent à l'entreprise, ce qui explique pourquoi ils sont dans la Trusted Zone.

La DB MySQL n'est pas en contact direct avec l'extérieur donc est hors de la DMZ et dans la Trusted Zone.

# choix des ports

port VoIP: 5060 car il assume aussi bien le TCP que l UDP

port B2B: 443 car besoin d'un certificat HTTPS sécurisée pour les échanges bancaires

port vitrine: 80 car un certificat HTTP suffit car pas d'échanges bancaires

port SOA externe et interne: 8001 ils sont similaires car 2 serveurs différents

port mail: 587

port résolveur DNS: 53

port DB: 3306

![schema final](https://user-images.githubusercontent.com/73338107/162218602-3859c424-711a-4b09-b8b8-9a457cfb6742.PNG)

