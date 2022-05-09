# choix de répartition

Nous avons décidé d'organiser nos VPS selon les différentes zones de notre schéma réseau à savoir la DMZ, la Trusted Zone, et la lan interne afin d'avoir la représentation la plus fidèle entre les différentes zones pour un souci de représentation et d'une relative sécurité vis à vis de la Trusted Zone. (VPS Louis 176.96.231.205 port 22)

![Capture](https://user-images.githubusercontent.com/73338107/162792179-dede47ce-fef1-4cc4-89e9-47ca914034a2.PNG)

## avantages

Meilleure représentation du produit final et plus proche de la réalité.

Les 3 VPS Sont nécessaires pour ce schéma mais seul 2 seront vraiment importants.

facilité d'implémentation d'autres modules car zone bien définie.

d'un point de vue sécurité, si le VPS DMZ ou un container crash ou se fait pirater dû à sa plus grandes exposition au monde extérieur, la base de donnée ainsi que le site interne est protégée d'un quelconque impact venant de l'autre VPS plus exposé aux attaques. Cela permet d'une part de ne pas perdre Les données de la DB et permet à l'entreprise de continuer à fonctionner le temp de remettre l'autre VPS opérationnel.

## inconvénients

Certains supports qui sont proches se trouvent sur différents VPS (ex B2B et DB) qui pourrait compliquer la communication. Cela peut alourdir la configuration des VPS afin de les faires communiquer.

Un VPS n'est quasiment pas utilisé.

dans le cas où on envisage l'ajout de nouveaux services, les VPS risquent d'être surchargé plus rapidement. leurs tailles sont de 980 MB, 300 KB d'utilisable. En sachant qu'un container fait en moyenne 40 KB.

La taille de nos VPS nous oblige à utiliser plus de 1 VPS. Cela peut alourdir l'admisitration et la configuration des 3 VPS qui au lieu de tout lier en 1 fois, nous demande d'une part de les faire communiquer, mais également de doubler certaine partie. Faisant d'une part une perte sèche de mémoire (même si minime), d'une autre part plus de temp et de difficulté d'administration.

Un gros point faible est l'obligation de la DB à communiquer avec internet pour fournir ses informations sur l autre VPS. dans l'immédiat c'est qqch qu'il faut à tout pris éviter, un point important sera mis sur la sécurité afin d'éviter toute fuite de donnée. (clé de cryptage ou autre.)
