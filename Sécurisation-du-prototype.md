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

1. Installer Fail2Ban : 
```
apt install fail2ban
```
2. Démarrer le service et créer un démarrage automatique : 
```bash
systemctl start fail2ban 
systemctl enable fail2ban
```
3. Vérifier le bon fonctionnement du service : 
```
systemctl status fail2ban
``` 
4. Ajouter la configuration suivante dans `/etc/fail2ban/jail.d/custom.conf` : 
```
[sshd]
enabled   = true
maxretry  = 3
findtime  = 1d
bantime   = 4w
ignoreip  = 127.0.0.1/8 11.22.33.44
```
5. Redémarrer le service : 
```
systemctl restart fail2ban
```
6. Vérifier que votre configuration a bien été appliqué : 
```
sudo fail2ban-client status
```

NB: La configuration n'a pas eu lieu sur le VPS car la résolution de source d'`apt` pour installer fail2ban ne fonctionne pas et ce, malgré plusieurs tentatives de corrections. La configuration proposée dans ce wiki est donc théorique.

## UFW 

UFW ou Uncomplicated Firewall est un pare-feu facile d'utilisation qui est préinstaller sur Ubuntu. Celui-ci nous sera utile pour bloquer tout les ports inutilisé du VPS. 

### Mise en place 

1. Activer UFW : 
```bash
sudo ufw enable
```
2. Configuration : 
```bash 
sudo ufw default deny incoming #Bloque par défaut les connexions entrantes 
sudo ufw default allow outgoing #Autorise par défaut les connexions sortantes
sudo ufw allow XX #Ouvre le port XX
```

3. Vérifier votre configuration : 
```
sudo ufw status verbose
```
 
## SSH

* Télécharger l'exécutable puTTY [ici](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* Lancer le logiciel pour arriver sur cette fenêtre : 

![image](https://user-images.githubusercontent.com/71312671/186513524-5b138ea2-ad52-41e3-aa1e-681405a01d64.png)

Dans l'espace `HostName (or IP address)`, taper votre nom de domaine et cocher la case SSH. Et cliquer sur `Open`.

![image](https://user-images.githubusercontent.com/71312671/186513993-d0cb0956-ed58-468c-8e8d-2efc84d2c684.png)

Une nouvelle fenêtre s'ouvre afin de vous connectez à votre utilisateur qui se trouve sur votre VPS. Une fois la connexion établie, confirmer la création des clés privée-publique. La connexion SSH est maintenant établie.

* Pour vous connectez, rendez-vous dans votre terminal et tapez ceci : 
```
ssh <utilisateur>@<domaine>
``` 

# Identification des risques résiduels

* Facteur humain (+ de prévention + de cours préparatoires SVP ALED)
* Virus, malware et ransomware 
* DoS

# Preuves fonctionnement sécurité : 
* SSH + permission root lock

![image](https://user-images.githubusercontent.com/71312671/186519301-a04b3ac7-69ae-4335-a272-cf3ec5f54116.png)
 
* Fail2Ban 

Cf : la note de bas de page [ici](https://github.com/LouisLombaert/Projet_Admin/wiki/S%C3%A9curisation-du-prototype#fail2ban)

* UFW 
