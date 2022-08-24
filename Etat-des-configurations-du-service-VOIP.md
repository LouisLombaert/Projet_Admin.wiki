# Installation d'Asterisk 

1. Mettez à jour votre cache des dépôts à l'aide de la commande :`apt-get update`
2. Installer Astérisk avec : `apt-get install asterisk -y`


# Configurations d'Asterisk
## Pour commencer 

Les fichiers de configuration se situent dans `/etc/asterisk`. 

Nous vous recommandons de faire une copie de chaque fichiers que vous comptez modifier. Par exemple, avant de modifier le fichier `sip.conf`, tapez cette commande : `cp /etc/asterisk/sip.conf /etc/asterisk/sip.conf.bak`. Celle-ci vous permettra de faire une backup du fichier en cas de problèmes.

Des exemples de configuration sont également disponible dans le répertoire `src/router/asterisk/configs/`


## Explication de la configuration

Ci-dessous se trouve les 4 fichiers de configuration pour le projet de l'entreprise WoodyToys. D'autres fichiers existent mais ne sont pas nécessaire dans ce cadre.

Les explications pour modifier les fichiers ci-dessous ainsi que pour la maintenance se trouvent [ici](https://github.com/LouisLombaert/Projet_Admin/wiki/Documentation-du-service-VoIP)
##

### Fichier sip.conf
Ce fichier contient la configuration globale d'Asterisk

```
[general]
context=public          ; Contexte par defaut d'un appel = si pas connu dans le service
bindport=5872           ; Ecoute sur le port 5872 (port par d  faut de SIP = 5060)
srvlookup=yes           ; Utilise le DNS pour les appels sortant
language=fr             ; D  fini la langue
allowguest=yes          ; Authorise les appels ext  rieru entrant

transport=udp
udpbindaddr=0.0.0.0     ; Ecoute sur toutes les interfaces pour des requ  te UDP
tcpenable=no            ; Desactive le support TCP

videosupport=no

localnet=192.168.0.3    ; Adresse IP dans le reseau local
externip=51.75.202.243    ; Adresse IP publique
tlsenable=no
nat=yes   
```
Paramètre | But 
--------- | ---  
context   | Contexte d'un appel si l'appelant n'est pas un utilisateur connu
bindport  | Port d'écoute de SIP 
srvlookup | Autorise ou non les appels via nom DNS
language  | Définis la langue utilisée
allowguest | Autorise ou non les appels extérieur entrant
udpbindaddr | Adresse IP de l'interface qui écoute les requêtes  UDP
tcpenable | Active ou non le support TCP
videosupprot | Active ou non le support vidéo
localnet | Adresse IP du serveur dans le réseau local
externip | Adresse IP du serveur en publique
tlsenable | Active ou non TLS
nat | Sigale la présence d'un NAT

##
### Fichier users.conf
Ce fichier contient la configuration des utilisateurs du service. 

* `[general]` défini des paramètres globaux pour les utilisateurs
* ` [conf_template](!)` défini des paramètres redondant pour tout les utilisateurs 
* `[100](conf_template)`défini les paramètres de l'utilisateur détenant le numéro 100. On lui applique également les paramètres définis dans `[conf_templates]`
##
La programmation d'un utilisateur doit, au minimum, suivre ce format : 
```
[NUMERO DE L'UTILISATEUR]
username= NOM D'UTILISATEUR     
secret= MOT DE PASSE DE L'UTILISATEUR 
context= CONTEXTE DE L'UTILISATEUR

AUTRES PARAMETRES
```

##
```
[conf_template](!)
type=friend                        
host=dynamic                       
dtmfmode=rfc2833                   
#disallow=all                     
allow=all                          
nat=yes
hassip=yes                        
hasiax=no                          
callwaiting = yes                  
transfer=yes                       
canpark=yes
hasvoicemail=yes                  
qualify=yes
threewaycalling=yes

; UTILISATEURS


; direction
[100](conf_template)
username=directeur      
secret=@directeur@1234  
context=direction       
mailbox=100             

[101](conf_template)
username=secretaire
secret=@secretaire@1234
context=direction
mailbox=101


; commerciaux
[200](conf_template)
username=commercial1
secret=@commercial1@1234
context=commercial
mailbox=200

[201](conf_template)
username=commercial2
secret=@commercial2@1234
context=commercial
mailbox=201


; comptabilit

[301](conf_template)
username=comptabilite1
secret=@compta1@1234
context=compta
mailbox=301

[302](conf_template)
username=comptabilite2
secret=@compta2@1234
context=compta
mailbox=302


; atelier
[400](conf_template)
username=atelier
secret=@atelier@1234
context=atelier
mailbox=400
```
Paramètre | But 
--------- | ---
type | Défini le type de l'appel (sortant/entrant/les 2)
host | Défini l'adresse IP de l'appareil de l'utilisateur => dynamic si elle n'est pas fixe
dtmfmode | Défini le formart DTMF
disallow | Désactive un codec
allow | Active un codec
nat | Signal qu'il y a de la NAT dans le réseau
hassip | Active le peer-to-peer de SIP
callwaiting | Active ou non la mise en attente d'un appel
transfer | Active ou non le transfert d'appel
canpark | Active ou non la file d'attente des appels
hasvoicemail | Active les boites voicemail
qualify | Permet de vérifier si un appareil est encore connecté
username | nom d'utilisateur d'un utilisateur
secret | Mot de passe pour se connecter à cet utilisateur
context | Contexte de l'utilisateur
mailbox | Numéro de la boite voicemail

##

### Fichier voicemail.conf
Ce fichier contient la configuration pour les boites voicemails.

* `[general]` défini des paramètres globaux pour les boites.
* `[NOM]` défini un nom pour un ensemble de boite. Dans notre cas, on s'en sert pour séparer les boites par services de l'entreprise. 

##
La programmation d'une boite doit, au minimum, suivre ce format : 
```
NUMERO DE LA BOITE => CODE PIN, USERNAME
```
##
```
[general]
maxmsg=100      
maxsecs=0       
minsecs=2       
maxlogins=3     
review=no
saycid=no

[voicemail_direction]
100 => ,directeur
101 => ,secretaire

[voicemail_comercial]
200 => ,commercial1
201 => ,commercial2

[voicemail_compta]
301 => ,comptabilite1
302 => ,comptabilite2

[voicemail_atelier]
400 => ,atelier
```

Paramètres | But
---------- | ---
maxmsg | Nombre maximum de message que peut contenir une boite
maxsec | Durée maximal d'un message (si 0 -> temps illimité)
minsecs |Temps minimal d'un message
maxlogins | Nombre de tentatives de connexion avant blocage
saycid | Ne dicte pas le numéro de l'appelant avant de jouer le message

##

### Fichier extension.conf
Ce fichier contient la gestion des appels. Ce fichier permet de définir comment Astérisk doit réagir en fonction du contexte de l'utilisateur et du numéro qu'il appel.

* `[general]`défini des paramètres globaux pour les extensions
* `[NOM]` est le nom du contexte et défini le traitement pour tout appel ayant celui-ci.

##
La programmation d'une extension dois, au minimum, suivre ce format : 
``` 
exten => NUMERO APPELE, PRIORITE, ACTION, (TIMEOUT)
```
## 
```
[general]
language=fr

; les voicemail sont accessible au numero X9X

[direction]
exten => _1[0-8]X, 1, Dial(SIP/${EXTEN},30)
exten => _1[0-8]X, 2, Voicemail(${EXTEN}@voicemail_direction,u)

; voicemail
exten => 190, 1, Answer()
exten => 190, 2, VoiceMailMain(${CALLERID(num)}@voicemail_direction)

; appel autres services
exten => _2[0-8]X, 1, Goto(commercial,${EXTEN},1)
exten => _3[0-8]X, 1, Goto(compta,${EXTEN},1)
exten => _4[0-8]X, 1, Goto(atelier,${EXTEN},1)



[commercial]
exten => _2[0-8]X, 1, Dial(SIP/${EXTEN},30)
exten => _2[0-8]X, 2, Voicemail(${EXTEN}@voicemail_comercial,u)

; voicemail
exten => 290, 1, Answer()
exten => 290, 2, VoiceMailMain(${CALLERID(num)}@voicemail_comercial)

; appel autres services
exten => _1[0-8]X, 1, Goto(direction,101,1)
exten => _3[0-8]X, 1, Goto(compta,${EXTEN},1)
exten => _4[0-8]X, 1, Goto(atelier,${EXTEN},1)



[compta]
; 1er compta dispo
exten => 300, 1, Dial(SIP/301&SIP/302, 30)
exten => 300, 2, Hangup

; un compta en particulier
exten => _3[0-8]X, 1, Dial(SIP/${EXTEN},30)
exten => _3[0-8]X, 2, VoiceMail(${EXTEN}@voicemail_compta,u)

; voicemail

exten => 390, 1, Answer()
exten => 390, 2, VoiceMailMain(${CALLERID(num)}@voicemail_compta)

; appel autres services
exten => _1[0-8]X, 1, Goto(direction,101,1)
exten => _2[0-8]X, 1, Goto(commercial,${EXTEN},1)
exten => _4[0-8]X, 1, Goto(atelier,${EXTEN},1)

[atelier]
exten => _4[0-8]X, 1, Dial(SIP/${EXTEN},30)
exten => _4[0-8]X, 2, VoiceMail(${EXTEN}@voicemail_atelier,u)

; voicemail
exten => 490, 1, Answer()
exten => 490, 2, VoiceMailMain(${CALLERID(num)}@voicemail_atelier)

; appel autres services
exten => _1[0-8]X, 1, Goto(direction,101,1)
exten => _2[0-8]X, 1, Goto(commercial,${EXTEN},1)
exten => _3[0-8]X, 1, Goto(compta,${EXTEN},1)


[public]
extens => _[1-4]XX, 1, Goto(direction,101,1)
```
# Lancement d'Asterisk

Une fois vos fichiers configurés et sauvegardés, vous pouvez lancer asterisk avec la commande `/etc/init.d/asterisk start`.

Rendez-vous [ici](https://github.com/LouisLombaert/Projet_Admin/wiki/Documentation-du-service-VoIP#troubleshouting) en cas de problème(s).

# Conteneur docker

### Construire l'image 
Créer un dossier qui contiendra les fichier de configuration : 
```bash
mkdir voip
```
Metter les fichiers de configuration dans le dossier `voip`. Les fichiers de ce projet se trouvent [ici](https://github.com/LouisLombaert/Projet_Admin/tree/main/Voip). 

Quitter le dossier `voip` et taper cette commande : 
 `docker build voip -t voip`

L'image est maintenant créée. Vous pouvez la voir à l'aide de la commande : 
```bash
docker image ls
```

### Construire le conteneur
Une fois l'image construite tapez cette commande:

`sudo docker run -d -p 5872:5872/udp -p 10000:10000/udp -p 10001:10001/udp -p 10002:10002/udp -p 10003:10003/udp -p 10004:10004/udp -p 10005:10005/udp -p 10006:10006/udp -p 10007:10007/udp -p 10008:10008/udp -p 10009:10009/udp -p 10010:10010/udp -p 10011:10011/udp -p 10012:10012/udp -p 10013:10013/udp -p 10014:10014/udp -p 10015:10015/udp -p 10016:10016/udp -p 10017:10017/udp -p 10018:10018/udp -p 10019:10019/udp -p 10020:10020/udp voip` 

### Lancer le conteneur
```
docker start voip
``` 

### Accéder au conteneur 
```
docker exec -ti voip /bin/bash
```

# Sources
https://www.voip-info.org/asterisk-config-extensionsconf/

https://www.networklab.fr/configuration-basique-dasterisk/

http://www.asteriskdocs.org/en/2nd_Edition/asterisk-book-html-chunk/asterisk-APP-D-SECT-41.html

https://wiki.asterisk.org/wiki/display/AST/Configuring+Voice+Mail+Boxes

https://www.networklab.fr/configuration-basique-dasterisk/
