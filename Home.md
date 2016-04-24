# Projet réseau

## Serveur DNS

 - ### Description
Ce dépot contient les configurations DNS pour un serveur DNS dans une image docker.
Ce container docker se trouve sur le vps de Simon.

 - ### Comment le créer?
Pour lancer le dépot, on utilise la commande :
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp ubuntu    (la première fois)
- sudo docker run -itd --name=DNS -p 53:53 -p 53:53/udp simponchau/dns   (pour lancer depuis l'image que l'on a créer)

 - ### Comment le configurer?
Il fonctionne avec bind. Pour l'installer ==> apt-get install bind9
- Le fichier de zone du dns est confguré dans le fichier /etc/bind/db.ephec-ti.
- La zone est déclarée dans le fichier /etc/bind/named.conf.local.

## Serveur WEB

 - ### Description
Ce serveur Web est accessible par tous les utilisateurs d'internet et est addressé à tous les clients.
Ce container docker se trouve sur le vps de Simon.

 - ### Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=WEB -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=WEB -p 80:80 simponchau/web (pour lancer depuis l'image que l'on a créer)

 - ### Comment le configurer?
Il fonctionne avec apache. Pour l'installer ==> apt-get install apache2
- La page html se trouve dans le fichier /var/www/html
- Les config se trouvent dans /etc/apache2

## Serveur B2B

 - ### Description
Ce serveur Web est accessible par tous les utilisateurs d'internet et est addressé aux autres entreprises.
Ce container docker se trouve sur le vps de Cyril.

 - ### Comment le créer?
Pour lancer le serveur web, on utilise cette commande : 
- sudo docker run -itd --name=B2B -p 80:80 ubuntu (la première fois)
- sudo docker run -itd --name=B2B -p 80:80 simponchau/b2b (pour lancer depuis l'image que l'on a créer)

 - ### Comment le configurer?
Il fonctionne avec apache. Pour l'installer ==> apt-get install apache2

Il faut également installer php car il communique avec la base de donnée à l'aude de celui-ci. Pour l'installer ==> apt-get install php5-common libapache2-mod-php5 php5-cli
- La page html se trouve dans le fichier /var/www/html
- Les config se trouvent dans /etc/apache2