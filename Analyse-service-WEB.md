# Besoins techniques

* On doit fournir un service web qui contient 3 sites fournis par l'entreprise : 
   - un site vitrine statique en HTML/CSS qui a pour URL "www.woodytoys.be"
   - un site de vente réservée aux revendeurs en PHP, avec une base de données MySQL et dont l'URL est "b2b.woodytoys.be"
   - un site interne également en PHP et avec une db MySQL

# Identification et comparaison des solutions possibles

1. IIS : service web de Microsoft, disponible uniquement sur des serveurs Windows.

2. Apache : service web très populaire. Il existe depuis 1995. Il est open source et sa dernière version date du 14 mars 2022.

3. Nginx : service web également populaire. Il existe depuis 2004. Il est open source et sa dernière version date du 25 janvier 2022.

4. Google web service : service web de Google qui découle d'Apache.


# Solution choisie et justification

Nous avons choisi de partir sue le service web Apache. Plusieurs éléments ont motivé ce choix : il est régulièrement mis à jour ; il est open source, ce qui nous évite de payer une licence ; il est compatible avec Linux donc fonctionnera sur nos VPS ; son support et sa documentation sont conséquents, nous facilitant la vie en cas de problèmes et il supporte le PHP. Pour terminer, ce choix a été fait car nous nous sommes déjà familiarisé avec Apache durant le quadri 1. 

Nous listons également ci-dessous quelques raisons de pourquoi les autres solutions envisagées ont été écarté:

* IIS : ce service est propriétaire et ne tourne pas sur Linux.
* Nginx : il n'est pas possible d'intégrer de module PHP directement et nécessite d'utiliser l'aspect reverse proxy du service pour cela, ce qui complique la configuration en général. 
* Google web service : ce service est propriétaire.
    

# Eléments de configuration

* Site vitrine : 
  - URL : www.m1-4.ephec-ti.be (représente www.woodytoys.be)
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Les fichiers partagés se trouvent dans /ver/www/html/vitrineWoody

* Site B2B : 
  - URL : b2b.m1-4.ephec-ti.be (représente b2b.woodytoys.be)
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Configurer pour supporter le PHP (activer le module dédié)
  - Les fichiers partagés se trouvent dans /ver/www/html/b2b

* Site interne 

  - URL : www.local.m1-4.ephec-ti.be
  - Ecoute les requêtes HTTP (port TCP 80)
  - Si HTTPS, rediriger les requêtes du port 80 sur le port TCP 443 
  - Configurer pour supporter le PHP (activer le module dédié)
  - Les fichiers partagés se trouvent dans /ver/www/html/interneWoody