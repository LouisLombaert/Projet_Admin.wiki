# Conventions et bonnes pratiques pour le repository

* Utilisation du français comme langage principale pour les commentaires dans le code et pour la rédaction du wiki.
* Le wiki : 
  * La langue utilisée est principalement le français
  * séparation en 7 sections : les ressources, le prototype, le service DNS public, le service web, les services internes, le service mail et le service VoIP.
  * Pour chacune des sections (hors celle des ressources), nous les séparons en 4 : analyse, configuration, documentation et sécurisation
  * La page Home contient la répartition des tâches dans le groupe et fait office de table des matières et contient les liens permettant d'accéder aux différentes pages du wiki
  * Les sources sont mises en à la fin des pages du wiki.

* Le code : 
  * Les commentaires, s'il y en a, sont rédigés en français.
  * Les commits contiennent un message concis synthétisant l'ajout effectué et si nécessaire, une description d'explication détaillée.
  * Utilisation du snake_case et camelCase pour déclarer des variables et des fonctions 
  * Utilisation du Kebab-Case pour nommer les fichiers ou variables pouvant se retrouver dans une URL.
  * Pour l'organisation du code, chaque service a un dossier qui lui est propre et qui contient ses fichiers de configuration.

![image](https://user-images.githubusercontent.com/71312671/170700552-580c976a-ddb4-4221-8892-717b9149d6e1.png)

Example : service VoIP
![image](https://user-images.githubusercontent.com/71312671/170700714-3476c2bf-5948-4042-b02d-014de3658da5.png)

# Workflow de développement 
Voici les différentes étapes derrière le développement d'un service : 
  1. Nous effectuons une analyse des besoins du client pour un service, on choisit la technologie et on liste des points de configuration où il faut faire attention.
  2. On fait valider l'analyse par le professeur, si tout est ok, on passe à la suite sinon on la retravaille jusqu'à ce que se soit bon.
  3. On fait des recherches supplémentaires afin d'avoir tous les détails pour réaliser la configuration.
  4. On récupère les fichiers de configuration sur son PC (en local) puis on les modifie pour qu'ils soient adaptés à nos besoins.
  5. On déploie la configuration sur le service et on s'assure qu'elle fonctionne (BONUS : on crée un conteneur docker pour nous faciliter le déploiement).
  6. On rédige la section configuration dans le wiki.
  7. On fait valider la configuration par le professeur, si tout est ok, on passe à la suite sinon on la retravaille jusqu'à ce que se soit bon.
  8. On rédige la documentation du service dans le wiki.
  9. On sécurise le service déployé sur le VPS (BONUS : on crée un conteneur docker qui contient la configuration sécurisée du service).
  10. On rédige la section sécurisation dans le wiki.
  11. On fait valider la documentation et la sécurisation, si tout est ok, on passe à la suite sinon on les retravaille jusqu'à ce que se soit bon.
  12. Le service est validé et opérationnel.

![Diagramme vierge (2)](https://user-images.githubusercontent.com/71312671/170709307-2c70241e-18b4-4d8e-9f06-1ab7dfecbbcf.png)

# Etat d'avancement et de fonctionnement du prototype

## Prototype
- Analyse : OK
- Configuration : En cours
- Documentation : En cours
- Sécurisation : En cours

## Service DNS public
- Analyse : OK
- Configuration : OK
- Documentation : En cours
- Sécurisation : En cours

## Service Web
- Analyse : OK
- Configuration : OK
- Documentation : En cours
- Sécurisation : En cours

## Service Internes
- Analyse : OK
- Configuration : En cours
- Documentation : En cours
- Sécurisation : En cours

## Service Mail
- Analyse : OK
- Configuration : En cours
- Documentation : En cours
- Sécurisation : En cours

## Service VoIP
- Analyse : OK
- Configuration : En cours
- Documentation : Ok
- Sécurisation : En cours


# Organisation du travail
Dans un premier temps, nous avons réparti les analyses, les configurations et les documentations entre nous.
Par la suite, nous avons décidé de ne pas avancer dans un service tant que son analyse n'était pas faite. A ce moment-là, la collaboration était assez importante pour rapidement finir cette partie.

Une fois les analyses faites et de par la nature des évaluations, tout le monde est parti en mode chacun pour soi afin de valider les configurations et les documentations au plus vite. Bien entendu, il y a toujours de l'entraide mais elle est beaucoup moins importante qu'en début de projet.

En ce qui concerne les sécurisations, nous avons décidé que ça serait premier arrivé, premier servi tant que le nombre total d'étoiles était respecté.

## Bilan 23/03
Le groupe est bien en marche, l'analyse DNS a été validé donc nous seront dans les  temps pour la deadline des records DNS

## Bilan 24/04
Le projet avance petit à petit mais nous sommes en retard. Nous avons décidé de faire le maximum pour avancer de manière plus conséquente sur le projet.
A ce stade, la plupart des analyses ont été faite (reste proto et services internes), la configuration DNS a été validé et on avance sur les autres configurations.

## Bilan 18/05
On avance mais on pense qu'on ne terminera pas pour la session de juin, donc nous avons choisit de faire valider le plus de choses possible sans pour autant se mettre en difficulté dans les autres cours.
Nos prévisions : 
  - analyses : OK
  - configurations : VoIP, DNS, WEB, Proto et éventuellement services internes OK. Le reste sera pour aout.
  - documentations : VoIP, DNS, Web, Proto et éventuellement services internes et mail OK. Le reste sera pour aout.
  - sécurisation : peut-être DNS. Le reste sera pour aout.

# Sources
https://code-garage.fr/blog/convention-nommage-kebab-case-snake-case-et-autres/
