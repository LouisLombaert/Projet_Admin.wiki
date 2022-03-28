
![image](https://user-images.githubusercontent.com/71312671/160466138-7b4447bf-507b-449c-811b-759f550487c6.png)



# Commentaires 

Les différents groupes de l'entreprises sont séparées en Vlan (direction, compta, commerciaux, hangar et atelier).

Les services DNS externes, mail, voidIP, B2B et vitrine sont accessible de l'extérieur et sont donc mis dans la DMZ.

Les services DNS internes et résolveurs se limitent à l'entreprise, ce qui explique pourquoi ils sont dans la Trusted Zone.

La DB MySQL n'est pas en contacte directe avec l'extérieur donc est hors de la DMZ et dans le Trusted Zone