
## 3 fichiers importants:
### named.conf (fichier de noms):
On ajoute dans ce fichier la zone maître ‘m1-4.ephec-ti.be’ (on précise donc que c’est une zone maître) et on précise également son fichier de zone ‘/etc/bind/db.ephec-ti’.

### db.ephec-ti (fichier de zone):
Le serveur DNS principal de notre domaine est ns.m1-4.ephec-ti.be, l’addresse mail de l’admin est l.lombaert@students.ephec.be. Le fichier contient des A pour les serveurs mail, web, b2b, voip et le ns (le seveur ns) qui renvoi vers les adresses ips des vps. Le record NS précise que le serveur ns.m1-4.ephec-ti.be est le serveur DNS principal de notre domaine. Le serveur mail (record MX) a comme nom mail.m1-4.ephec-ti.be, et le serveur web a comme alias (CNAME) www.m1-4.ephec-ti.be.

### Dockerfile (fichier Docker):

On utilise la librairie ubuntu. On télécharge les infos sur le package à partir d’internet et on fait une mise à jour de tous les packets. On installe ensuite bind9 (ainsi que la doc et les dépendances).  on copie les deux fichiers importants ver /etc/bind: named.conf et db.ephec-ti. On lance ensuite la commande named -g
