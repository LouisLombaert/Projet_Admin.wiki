# Besoins techniques:
Les clients doivent pouvoir joindre l’entreprise en voip depuis l'extérieur, via l'adresse contact@m1-4.ephec.be, ces appels arrivent chez la secrétaire. Les employés peuvent communiquer à l'intérieur et à l’extérieur de l’entreprise. 
Différents employés:
- Ouvriers: peuvent joindre les autres services internes
- Secrétaire: softphone -> peut contacter n’importe qui
- Comptables: 2 bureau -> 1 num par bureau + 1 num pour le premier comptable dispo: peuvent joindre tous le mondes sauf direction
- Commerciaux: peuvent joindre tous le monde sauf directeur
- Directeur: peut joindre tout le monde, ne peut pas être joint directement ( doivent passer par la secrétaire).

Les employés doivent disposer d’une boîte vocale, cela implique le rachat d’une autre entreprise -> on doit fusionner deux réseaux d’entreprises ( les 2 plans d'adressage doivent fusionner avec le moins de changement possible -> 2 serveurs de téléphonie doivent pouvoir se contacter.

BONUS: fonctionalités secondaires (visioconférences, passerele vers télepho,ie classique)

# Identifications et comparaisons des solutions disponibles
- Asterisk: IPBX (PABX (Private Automatic Branch exChange (commutateurs téléphoniques) ip) complet et performant, personnalisable
- Freeswitch: logiciel open source, communication en temps réel
- CallWeaver: IPBX open source, indépendant, dirigé par la communauté
- Sipx: IPBX open source sous Linux
- Bayonne: IPBX open source, évolutif et indépendant des médias 
- 3CX: IPBX prêt à l’emploi (payant)
- Sipleo: IPBX destiné aux entreprises  (payant)

# Solutions choisies et justifications
Nous avons choisi l’IPBX Asterisk, en effet, celui-ci dispose des avantages suivant:
- souple (compatible avec la majorité des protocoles)
- open source
- permet la connexion de lignes téléphoniques analogiques
- administration simple (interface intuitive)

Voici la liste des autres solutions et pourquoi nous les avons écartés:

- 3CX, Sipleo: pas open source
- Bayonne: moin bien documenté, la configuration du matériel est beaucoup plus complexe, par rapport à Asterisk
- Sipx: moins documenté que Asterisk
- CallWeaver: dernière maj date d’il y a plusieurs années, semble délaissé par ses développeurs.
- Freeswitch: moins populaire que Asterisk, donc moins documenté

# Éléments de configurations
Installer Asterisk dans un conteneur docker. 

L’adresse de contact (contact@m1-4.ephec.be) est définie dans le serveur mail.
4 fichiers de configuration:
/etc/asterisk/sip.conf
/etc/asterisk/users.conf
/etc/asterisk/extensions.conf
/etc/asterisk/voicemail.conf

### /etc/asterisk/sip.conf:
éventuellement modifier la langue (anglais -> français)

### /etc/asterisk/users.conf:
configurer les utilisateurs (directeur, secrétaire, ouvriers, comptables, commerciaux)
type:  peer (appel sortant), user (appel entrant), friend  (appel sortant + entrant)

### /etc/asterisk/extensions.conf:
configurer les contextes: les utilisateurs faisant partie d’un contexte peuvent communiquer entre eux …


### /etc/asterisk/voicemail.conf:
configurer la boîte vocale



