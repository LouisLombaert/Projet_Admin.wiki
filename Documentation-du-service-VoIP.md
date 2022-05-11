# Explication des fichiers de configuration

### sip.conf
Ce fichier contient la configuration globale d'Astérisk.

### users.conf
Ce fichier permet de configurer tout les utilisateurs du service. C'est ici que l'on peut ajouter/modifier/supprimer les utilisateurs présent dans le service VoIP.

### voicemail.conf
Ce fichier permet de configurer les boites voicemail des utilisateurs. C'est ici que l'on peut ajouter/modifier/supprimer les boites voicemail des utilisateurs du service VoIP.

### extension.conf
Ce fichier contient la gestion des appels. Ce fichier permet de définir comment Astérisk doit réagir en fonction du contexte de l'utilisateur et du numéro qu'il appel.

# Table d'adressage des numéros
Chaque service dispose de 90 numéros (de X00 à X89) et 10 numéros de voicemail (de x90 à x99). Le X correspond à un numéro de 1 à 9 et est identique pour tout les utilisateurs dans un même service. Si un service à besoins de plus de 90 numéros, il y a moyen de prendre chez ceux destinés aux boites voicemail tant qu'il sont non-utilisés. Si cela ne suffit toujours pas, l'adressage actuel ne fonctionnera pas.

Service | Poste | Numéro  
------- | ----- | ------
Direction | ---------- | 100 -> 189 
Direction |  directeur | 100
Direction | secrétaire | 101
Voicemail_direction | ---------- | 190
--------- | ---------- | ---
Commercial | ---------- | 200 -> 289
Commercial | commercial1 | 200
Commercial | commercial2 | 201
Voicemail_commercial | ---------- | 290
--------- | ---------- | ---
Compta | ---------- | 300 -> 390
Compta | comptabilitefixe | 300
Compta | comptabilite1 | 301
Compta | comptabilite2 | 302
Voicemail_compta | ---------- | 390
--------- | ---------- | ---
Atelier | ---------- | 400 -> 490
Atelier | atelier | 400
Voicemail_atelier | ---------- | 490


# Modification du service
## Ajout d'un utilisateur 

Rendez-vous dans le fichier `users.conf` et rajouter du code qui respecte ce format : 
```
[NUMERO DE L'UTILISATEUR](conf_template)
username= NOM D'UTILISATEUR     
secret= MOT DE PASSE DE L'UTILISATEUR 
context= CONTEXTE DE L'UTILISATEUR
```
Voici un exemple : 
```
[500](conf_template)
username=utilisateurtest     
secret=1bonmotdepasse 
context=test
```
On a rajouté l'utilisateur _utilisateurtest_ ayant pour mot de passe _1bonmotdepasse_ et un context _test_. On a attribué le numéro 500 à celui-ci.


Le code `(conf_template)` défini des paramètres par défaut pour tout utilisateur. Si un des ces paramètres ne convient pas au nouvel utilisateur, modifier le directement dans le code de celui-ci. Par exemple : 
```
[500](conf_template)
username=utilisateurtest     
secret=1bonmotdepasse 
context=test
type=peer
host=static
```
Dans cet exemple, le type a été changer en _peer_ (au lieu de _friend_) et l'host en _static_ (au lieu de _dynamic_).

## Ajout d'une boite voicemail
Rendez-vous dans le fichier `voicemail.conf` et rajouter du code qui respecte ce format : 
```
[NOM DU VOICEMAIL]
NUMERO DE L'UTILISATEUR => CODE ACCES, NOM D'UTILISATEUR (le même que username dans user.conf)
```
Voici un exemple : 
```
[voicemail_direction]
100 => 3461, directeur
101 => 6134, secretaire
```
Regrouper tout les numéros d'une même service dans un même voicemail afin de faciliter la compréhension et l'utilisation du code. Par exemple, tous les utilisateurs de la direction sont dans `[voicemail_direction]`

## Modifier le comportement d'un appel
Rendez-vous dans le fichier `extension.conf` et rajouter du code qui respecte ce format : 
```
[CONTEXTE]
exten => NUMERO APPELER, PRIORITE, ACTION, TIMEOUT)
```
Voici un exemple : 
```
[direction]
exten => 100, 1, Dial(SIP/${EXTEN}, 30)
exten => 100, 2, Voicemail(${EXTEN}@voicemail_direction)
```
Pour les utilisateur ayant le contexte _direction_, si on appel le numéro 100, son téléphone va sonner pendant 30 secondes et on attend qu'il répond. S'il ne réponds pas, on peut laisser un message sur sa boite voicemail

A noter, que l'on peut prendre une range de numéro (ex: 100 à 150) au lieu d'un numéro unique. 
La notation se fait ainsi : `_1[0-5]X` 
   * _ : signal que ce n'est pas un numéro unique
   * 1 : le numéro commence par 1
   * [0-5] : le deuxième chiffre du numéro est 0, 1, 2, 3, 4 ou 5
   * X : le dernier numéro est un chiffre de 0 à 9 (== [0-9])

# Mise à jour d'Astérisk

1. Sauvegarder vos fichiers de configuration (`sip.conf, users.conf, extension.conf, voicemail.conf`).
2. Rendez-vous en ligne de commande et tapez `apt-get update && sudo apt-get upgrade`
3. Ensuite, tapez `apt-get install asterisk -y`
4. Remplacer les fichiers de configuration par défaut par ceux sauvegarder à l'étape 1.
NB : si vous voulez garder le contenu des voicemail durant la mise à jour, sauvegarder le fichier `/var/spool/asterisk/voicemail/ ` 

# Troubleshouting