# Identification des risques 

* Le facteur humain : 

Ce genre de problème est souvent sous estimé alors qu'il comporte un risque évident de sécurité que ce soit via des erreurs de manipulation, des divulgations de mots de passe, des téléchargement douteux, des attaques de l'intérieur, etc. 

* Attaque par brute force :

Cette attaque consiste à tester une à une toute les possibilités de mot de passe et d'identifiant afin de se connecter sur le compte cible. 

* Attaque par dictionnaire : 

Similaire à l'attaque par brute force, l'attaque consiste à tester tous les mots d'un dictionnaire donné afin de se connecter sur le compte cible.

* Attaque par déni de service (DoS) : 

Cette attaque consiste à surcharger le VPS de divers requêtes afin de le surcharger. L'objectif étant de bloquer totalement l'accès au VPS ou dans le meilleur des cas, le rendre extrêmement lent.

* Virus, malware, ransomware 

Cette attaque consiste à injecter un programme malveillant sur la machine cible. Les objectifs étant d'obtenir des informations sensibles, prendre le contrôle de la cible, bloquer la machine afin d'obtenir une rançon, etc.
 

# Contre-mesures contrant les risques identifiés

* Attaque par brute force ou dictionnaire : 

  * S'assurer de la mise en place de mot de passe fort, c'est-à-dire comportant au moins des majuscules, des minuscules, des chiffres et n'étant pas un simple mot.
  * Bloquer la connexion après un certains nombres de tentatives de connexions 
  * Mettre en place une politique de renouvèlement des mots de passe tout les X temps
  * Mise en place de connexion SSH

* Attaque par déni de service (DoS) : 
  * Mettre en place un pare-feu pour reconnaitre et arrêter les attaques DoS
  * Mettre en place un système de filtrages afin de reconnaitre les paquets de données anormaux 
  * Un serveur secondaire afin de remplacer le primaire en cas de problème peut être envisager

* Virus, malware, ransomware 
  * Mettre un anti-virus 
  * Désactiver les ports inutiles
  * Empêcher le téléchargement sur la machine que l'utilisateur ne dispose pas de permissions administrateurs 
  * Mettre régulièrement à jour la machine 

* Facteur humain 
  * Limiter le nombre de compte disposant des permissions administrateurs 
  * Informer les utilisateurs des risques encouru à cause de mauvaise pratique 
  * Faire de la prévention


# Choix des contre-mesures et justification

## Fail2Ban
 
Fail2Ban est un service de sécurité qui cherche les tentatives répétées de connexions infructueuses et qui banni temporairement les IP ayant trop de tentatives ratées

### Mise en place 

1. Installer Fail2Ban : `apt install fail2ban`
2. Démarrer le service et créer un démarrage automatique : 
```bash
systemctl start fail2ban 
systemctl enable fail2ban
```
3. Vérifier le bon fonctionnement du service : `systemctl status fail2ban


# Identification des risques résiduels

