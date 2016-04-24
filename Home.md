# Projet réseau

## Serveur DNS

Ce dépot contient les configurations DNS pour un serveur DNS dans une image docker.
Ce container docker se trouve sur le vps de Simon.
Pour lancer le dépot, on utilise la commande :
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp ubuntu    (la première fois)
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp simponchau/dns   (pour lancer depuis l'image que l'on a créer)

Il fonctionne avec bind. Pour l'installer ==> apt-get install bind9

 - Le fichier de zone du dns est confguré dans le fichier /etc/bind/db.ephec-ti.

 - La zone est déclarée dans le fichier /etc/bind/named.conf.local.

## Serveur WEB
Ce serveur Web est accessible par tous les utilisateurs d'internet et est addressé à tous les clients.
Ce container docker se trouve sur le vps de Simon.
Pour lancer le serveur web, on utilise cette commande : 
 - sudo docker run -itd --name=WEB -p 80:80 ubuntu (la première fois)
 - sudo docker run -itd --name=WEB -p 80:80 simponchau/web (pour lancer depuis l'image que l'on a créer)

Il fonctionne avec apache. Pour l'installer ==> apt-get install apache2

 - La page html se trouve dans le fichier /var/www/html
 - Les config se trouvent dans /etc/apache2

