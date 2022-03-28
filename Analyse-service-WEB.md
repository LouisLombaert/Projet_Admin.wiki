# Besoins techniques

* On doit fournir un service web qui contient 3 sites fournis par l'entreprise : 
   - un site vitrine statique en HTML/CSS qui a pour url "www.woodytoys.be"
   - un site de vente réservé aux revendeurs en PHP, avec une base de donnée MySQL et dont l'url est "b2b.woodytoys.be"
   - ? un site interne ?

# Identification et comparaison des solutions possibles

1. IIS : service web de Microsoft, disponible uniquement sur des serveurs Windows.

2. Apache : service web très populaire. Il existe depuis 1995. Il est open source et sa dernière version date du 14 mars 2022.

3. Nginx : service web également populaire. Il existe depuis 2004. Il est open source et sa dernière version date du 25 janvier 2022.

4. Google web service : service web de Google qui découle d'Apache.


# Solution choisie et justification

Nous avons choisi de partir sue le service web Apache. Plusieurs éléments ont motivé ce choix : il est régulièrement mis à jour ; il est open source, ce qui nous évite de payer une licence ; il est compatible avec linux donc fonctionnera sur nos VPS ; son support et sa documentation est conséquent, nous facilitant la vie en cas de problèmes et il supporte le PHP. Pour terminer, ce choix a été fait car nous nous sommes déjà familiarisé avec Apache durant le quadri 1. 

Nous listons également ci-dessous quelques raisons de pourquoi les autres solutions envisagées ont été écarté:

* IIS : ce service est propriétaire et ne tourne pas sur linux.
* Nginx : il n'est pas possible d'intégrer de module PHP directement et nécessite d'utiliser l'aspect reverse proxy du service pour cela, ce qui complique la configuration en générale. 
* Google web service : ce service est propriétaire.
    

# Eléments de configuration

* Site vitrine : 
  - url : www.woodytoys.be
  - Ecoute les requête HTTP
  - Les fichiers partagés se trouvent dans /ver/www/html/vitrineWoody

* Site B2B : 
  - url : b2b.woodytoys.be
  - Ecoute les requêtes HTTP
  - Configurer pour supporter le PHP
  - Les fichiers partagés se trouvent dans /ver/www/html/b2b

* Site interne ?