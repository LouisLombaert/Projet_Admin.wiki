# Fichier de configurations
### Fichier sip.conf
```
[general]
context=public          
blindport=5060          
srvlookup=yes           
language=fr             
allowguest=yes          


udpbindaddr=0.0.0.0     
tcpenable=yes          
tcpbindaddr=0.0.0.0     


localnet=192.168.0.3   
externip=192.168.0.3    
```

### Fichier users.conf

```
[general]

hasvoicemail=yes        
hassip=yes             
callwaiting=yes
threewaycalling=yes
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

[101](conf_template)
username=secretaire     
secret=@secretaire@1234 
context=direction       


; commerciaux
[200](conf_template)
username=commercial1      
secret=@commercial1@1234  
context=commercial       

[201](conf_template)
username=commercial2      
secret=@commercial2@1234  
context=commercial   
 

; comptabilité
[300](conf_template)
type=peer                  
username=comptabilitefixe    
secret=@comptafixe@1234  
context=compta

[301](conf_template)
username=comptabilite1     
secret=@compta1@1234  
context=compta

[302](conf_template)
username=comptabilite2     
secret=@compta2@1234  
context=compta


; atelier
[400](conf_template)
username=atelier
secret=@atelier@1234
context=atelier
```

### Fichier voicemail.conf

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

### Fichier extension.conf

```
[general]
static=yes
writeprotect=no
clearglobalvars=no

; les voicemail sont accessible au numéro X9X 
[direction]
exten => _1[0-8]X, 1, Dial(SIP/${EXTEN}, 30)
exten => _1[0-8]X, 2, Voicemail(${EXTEN}@voicemail_direction)

; voicemail
exten => 190, 1, Answer()
exten => 190, 2, VoiceMailMain(${CALLERID(num)}@voicemail_direction) 

; appel autres services
exten => _2[0-8]X, 1, Goto(commercial, ${EXTEN}, 1)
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
```

# Conteneur docker

### Construire l'image 
Rendez-vous dans le dossier contenant le DockerFile ([ici](https://github.com/LouisLombaert/Projet_Admin/tree/main/Voip) de la répertoire GitHub) et tapez cette commande :

 `docker build -t VOIP_image`

### Construire le conteneur
Une fois l'image construite tapez cette commande:

`docker run -d -p 5060:5060/udp --name VOIP_conteneur VOIP_image` 

### Lancer le conteneur
`docker start VOIP_image`
