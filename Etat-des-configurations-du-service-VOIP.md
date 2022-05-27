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
context=public         
bindport=5060        
srvlookup=yes          
language=fr            
allowguest=yes          


udpbindaddr=0.0.0.0     
tcpenable=no            


localnet=192.168.0.3    
externip=192.168.0.3    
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
localnet | Adresse IP du serveur dans le réseau local
externip | Adresse IP du serveur en publique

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
[general]

hasvoicemail=yes       
hassip=yes             
callwaiting=yes         
callwaitingcallerid=yes
transfer=yes
canpark=yes
cancallforward=yes
callreturn=yes
callgroup=1
pickupgroup=1
nat=yes


[conf_template](!)    
host=dynamic          
nat=yes               
dtmfmode=rfc2833      
type=friend           

          
disallow=all           
allow=ulaw             
allow=alaw             
allow=gsm             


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
 

; comptabilité
[300](conf_template)
type=peer                   ; Sert à contacter le 1er compatble dispo => pas d'appel sortant
username=comptabilitefixe    
secret=@comptafixe@1234  
context=compta
mailbox=300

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
hasvoicemail | Active les boites voicemail
hassip | Active le peer-to-peer de SIP
callwaiting | Active ou non la mise en attente d'un appel
callwaitingcallerid | Donne l'id de l'appelant à l'appelé si il y a eu une mise en attente
transfer | Active ou non le transfert d'appel
canpark | Active ou non la file d'attente des appels
cancallforward | Active ou non la redirection des appels
callgroup | Définis le groupe de l'appel
pickupgroup | Définis le groupe pour répondre => si callgroup = pickupgroup -> on peut répondre à l'appel
nat | Signal qu'il y a de la NAT dans le réseau
host | Défini l'adresse IP de l'appareil de l'utilisateur => dynamic si elle n'est pas fixe
dtmfmode | Défini le formart DTMF
type | Défini le type de l'appel (sortant/entrant/les 2)
disallow | Désactive un codec
allow | Active un codec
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
minmessage=2                 
maxsilence=1                  
maxlogins=3                  
saycid=no                    


[voicemail_direction]         
100 => 3461, directeur        
101 => 6134, secretaire       

[voicemail_comercial]
200 => 6794, commercial1
201 => 9476, commercial2

[voicemail_compta]
300 => 9999, comptabilitefixe         
301 => 1973, comptabilite1
302 => 3791, comptabilite2

[voicemail_atelier]
400 => 4613, atelier
```

Paramètres | But
---------- | ---
maxmsg | Nombre maximum de message que peut contenir une boite
minmessage | Durée minimal du message pour être sauvegarder en seconde
maxsilence | Temps de silence avant que le message soit considérer comme terminé en seconde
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
static=yes
writeprotect=no
clearglobalvars=no

; les voicemail sont accessible au numéro X9X 
[direction]                                                             ; indique à quel contexte appartient le traitement
exten => _1[0-8]X, 1, Dial(SIP/${EXTEN}, 30)                            ; si le numéro XXX est appelé, faire sonner chez le destinataire pendant 30 sec
exten => _1[0-8]X, 2, Voicemail(${EXTEN}@voicemail_direction)           ; si le destinataire ne réponds pas, redirection vers le voicemail

; voicemail
exten => 190, 1, Answer()                                               ; Astérisk réponds automatiquement
exten => 190, 2, VoiceMailMain(${CALLERID(num)}@voicemail_direction)    ; Lis les messages du voicemail si l'utilisateur existe

; appel autres services
exten => _2[0-8]X, 1, Goto(commercial, ${EXTEN}, 1)                     ; Redirige vers le traitement d'un autre contexte
exten => _3[0-8]X, 1, Goto(compta, ${EXTEN}, 1)
exten => _4[0-8]X, 1, Goto(atelier, ${EXTEN}, 1)



[commercial]
exten => _2[0-8]X, 1, Dial(SIP/${EXTEN}, 30)
exten => _2[0-8]X, 2, Voicemail(${EXTEN}@voicemail_comercial)

; voicemail
exten => 290, 1, Answer()
exten => 290, 2, VoiceMailMain(${CALLERID(num)}@voicemail_comercial)

; appel autres services
exten => _1[0-8]X, 1, Goto(direction, 101, 1)
exten => _3[0-8]X, 1, Goto(compta, ${EXTEN}, 1)
exten => _4[0-8]X, 1, Goto(atelier, ${EXTEN}, 1)



[compta]
; 1er compta dispo
exten => 300, 1, Dial(SIP/301&SIP/302, 30)
exten => 300, 2, Voicemail(300@voicemail_compta)

; un compta en particulier
exten => _3[0-8]X, 1, Dial(SIP/${EXTEN}, 30)
exten => _3[0-8]X, 2, VoiceMailMain(${CALLERID(num)}@voicemail_compta)

; voicemail
; voicemail commun
exten => 390, 1, Answer()
exten => 390, 2, VoiceMailMain(300@voicemail_compta)

;voicemail perso
exten => 391, 1, Answer()
exten => 391, 2, VoiceMailMain(${CALLERID(num)}@voicemail_compta)

; appel autres services
exten => _1[0-8]X, 1, Goto(direction, 101, 1)
exten => _2[0-8]X, 1, Goto(commercial, ${EXTEN}, 1)
exten => _4[0-8]X, 1, Goto(atelier, ${EXTEN}, 1)



[atelier]
exten => _4[0-8]X, 1, Dial(SIP/${EXTEN}, 30)
exten => _4[0-8]X, 2, VoiceMailMain(${CALLERID(num)}@voicemail_atelier)

; voicemail
exten => 490, 1, Answer()
exten => 490, 2, VoiceMailMain(${CALLERID(num)}@voicemail_atelier)

; appel autres services
exten => _1[0-8]X, 1, Goto(direction, 101, 1)
exten => _2[0-8]X, 1, Goto(commercial, ${EXTEN}, 1)
exten => _3[0-8]X, 1, Goto(compta, ${EXTEN}, 1)


[public]
extens => _[1-4]XX, 1, Goto(direction, 101, 1)
```
# Lancement d'Asterisk

Une fois vos fichiers configurés et sauvegardés, vous pouvez lancer asterisk avec la commande `/etc/init.d/asterisk start`.

Rendez-vous [ici](https://github.com/LouisLombaert/Projet_Admin/wiki/Documentation-du-service-VoIP#troubleshouting) en cas de problème(s).

# Conteneur docker

### Construire l'image 
Rendez-vous dans le dossier contenant le DockerFile ([ici](https://github.com/LouisLombaert/Projet_Admin/tree/main/Voip) de la répertoire GitHub) et tapez cette commande :

 `docker build -t VOIP_image`

### Construire le conteneur
Une fois l'image construite tapez cette commande:

`docker run -d -p 5060:5060/udp --name VOIP_conteneur VOIP_image` 

### Lancer le conteneur
`docker start VOIP_image`

# Sources
https://www.voip-info.org/asterisk-config-extensionsconf/

https://www.networklab.fr/configuration-basique-dasterisk/

http://www.asteriskdocs.org/en/2nd_Edition/asterisk-book-html-chunk/asterisk-APP-D-SECT-41.html

https://wiki.asterisk.org/wiki/display/AST/Configuring+Voice+Mail+Boxes

https://www.networklab.fr/configuration-basique-dasterisk/
