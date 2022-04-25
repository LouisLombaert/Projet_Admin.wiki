# choix de répartition

Nous avons décidé d'organiser nos VPS selon les différentes zones de notre schéma réseau à savoir la DMZ, la Trusted Zone, et la lan interne afin d'avoir la représentation la plus fidèle entre les différentes zones pour un souci de représentation et d'une relative sécurité vis à vis de la Trusted Zone. (VPS Louis 176.96.231.205 port 22)

![Capture](https://user-images.githubusercontent.com/73338107/162792179-dede47ce-fef1-4cc4-89e9-47ca914034a2.PNG)

## avantages

Meilleure représentation du produit final et plus proche de la réalité.

Les 3 VPS Sont nécessaires pour ce schéma mais seul 2 seront vraiment importants.

facilité d'implémentation d'autres modules car zone bien définie.

## inconvénients

Certains supports qui sont proches se trouvent sur différents VPS (ex B2B et DB) qui pourrait compliquer la communication.

Un VPS n'est quasiment pas utilisé.

dans le cas où on envisage l'ajout de nouveaux services, les VPS risquent d'être surchargé plus rapidement.

