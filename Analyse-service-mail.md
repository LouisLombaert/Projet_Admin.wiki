# Analyse mail
## besoins techniques
Notre service mail devra fournir: 
- Des adresses pour les employés (format:  nom.prenom@m1-4.ephec-ti.be)
- Deux adresses génériques: contact@m1-4.ephec-ti.be -> secrétaire
                            b2b@m1-4.ephec-ti.be -> commerciaux
- Client mail classique (pas de webmail)
- Pouvoir utiliser le mail en dehors de l’entreprise

## Identifications et comparaison des solutions disponibles
- mail : MUA en console, capable d’envoyer des mails. Ne peut récupérer des mails que depuis la mailbox locale (pas de IMAP/POP)
- mutt : MUA en console supportant IMAP et POP
- Alpine (Pine) : MUA en console, assez puissant (serait utilisé par Linus Torvalds) 
- fetchmail : MRA permettant de transférer les mails depuis un MDA distant vers la machine locale (IMAP/POP)
- procmail : MDA permettant le filtrage de messages entrant sur une mailbox
- dovecot : Serveur POP/IMAP incluant également un MDA
- sendmail : MTA par défaut sur les systèmes Unix.
- exim, postfix : MTA alternatifs
- roundcube : Webmail

## Solutions choisies et justification
Pour la partie récupération de messages (IMAP, POP), nous avons choisi d'utiliser Dovecot. En effet, il est facile a configurer, dispose d'une haute sécurité, est convivial pour les admins (messages d’erreurs simplifiés, …) et est open source. Voici pourquoi nous avons écarté les autres solutions:
- Roundcube: non car webmail
- Mail: récupèree que depuis mailbox locale
- Fetchmail: pas d’IMAP + pas d’ipv6 + pas d'accès distants

Pour la partie 'relai' de messages (SMTP), nous avons décidé d'utiliser Postfix car il est rapide, facile a administrer, documenté, sécurisé et il permet d'éviter les spams. Voici pourquoi nous avons écarté les autres solutions:
- Sendmail: difficile à configurer, moins sécurisé que Postfix
- Exim: moins documenté que Postfix

## Eléments de configuration
- Installer postfix ET dovecot dans un conteneur docker
- le nom de domaine doit être wooditoys.be (dns)
- Config dans /etc/postfix/main.cf: 
    * Les adresses doivent être sous le format: ‘user@m1-4.ephec-ti.be’ + adresses génériques.
    * Ne doit pas relayer les mails des réseaux externes
    * …
- Dans /etc/aliases, donner un alias par utilisateur ?
- Pour dovecot -> modifier /etc/dovecot/dovecot.conf, choisir entre pop3 et imap (pop3s ou imaps (encryption ssl))
   -> configurer la boîte de courriel dans /etc/dovecot/conf.d/10-mail.conf maildir ou mbox



