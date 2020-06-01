# Web
Pour nos services web externes, nous utilisons apache.
## www
### Configuration
Pour modifier la configuration du server, vous devez télécharger le dossier [confWebExtwww](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.163/confWebExtwww). Une fois dans ce dossier, vous y trouverez un dossier [html](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.163/confWebExtwww/html) dans lequel vous pouvez y mettre les pages html que vous shouhaitez.
### Installation
Il faut build une image sur base du dossier [confWebExtwww](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.163/confWebExtwww) pour ce faire : 
* docker build -t "nom d'image" confWebExtwww 

Ensuite, vous devez créer le container de la sorte: 
* docker run -d -p 80:80 "nom d'image"
## b2b
### Configuration
Pour modifier la configuration du server, vous devez télécharger le dossier [confWebExtb2b](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.26/confWebExtb2b). Une fois dans ce dossier, vous y trouverez un dossier [html](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.26/confWebExtb2b/html) dans lequel vous pouvez y mettre les pages html que vous shouhaitez.
### Installation
Il faut build une image sur base du dossier [confWebExtb2b](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.26/confWebExtb2b) pour ce faire : 
* docker build -t "nom d'image" confWebExtb2b 

Ensuite, vous devez créer le container de la sorte: 
* docker run -d -p 80:80 "nom d'image"
## Controle
Pour contrôler et vérifier que les serveurs web fonctionnent, tout d'abord s'assurer que les containers tournent bien grâce à la commande _sudo docker ps_ . Ensuite, je vous invite à vous rendre sur l'adresse ip de votre serveur de la sorte _ip:80_ sur votre navigateur et vérifier votre site.
# Base de données
Pour ce projet, nous utilisons une base de données de type mysql.
## Configuration
Pour modifier la configuration du serveur, vous devez télécharger le dossier [db](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.26/db). Une fois dans ce dossier, vous trouverez un fichier [setup.sql](https://github.com/flosalpietro/adminSys/blob/master/Config/Vps%20.26/db/setup.sql) dans lequel vous pouvez écrire votre propre script de création de schéma ou de tables.
## Installation
Il faut build une image sur base du dossier [db](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.26/db) pour ce faire : 
* docker build -t "nom d'image" db 

Ensuite, vous devez créer le container de la sorte: 
* docker run -d -p 3306:3306 "nom d'image"
## Controle
Pour contrôler et vérifier que votre serveur fonctionne, vérifier que le container tourne bien bien grâce à la commande _sudo docker ps_ .
# DNS externe
Pour notre dns, nous avons choisi d'utiliser bind9.
## Configuration
Pour modifier la configuration du serveur, vous devez télécharger le dossier [confDnsExtResystit](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.163/confDnsExtResystit). Une fois dans ce dossier, vous y trouverez le fichier [db.wt1-10.ephec-ti.be](https://github.com/flosalpietro/adminSys/blob/master/Config/Vps%20.163/confDnsExtResystit/db.wt1-10.ephec-ti.be) qui contient le fichier de zone, ainsi que le fichier de configuration du serveur [named.conf](https://github.com/flosalpietro/adminSys/blob/master/Config/Vps%20.163/confDnsExtResystit/named.conf)
## Installation 
Il faut build une image sur base du dossier [confDnsExtResystit](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.163/confDnsExtResystit) pour ce faire : 
* docker build -t "nom d'image" confDnsExtResystit

Ensuite, vous devez créer le container de la sorte: 
* docker run -d -p 53:53/udp "nom d'image"
## Controle
Pour contrôler et vérifier que votre serveur fonctionne, vérifier que le container tourne bien bien grâce à la commande _sudo docker ps_ . Ensuite, je vous invite à tester une commande dig d'abord sur votre serveur dns, et ensuite une commande dig globale pour vérifier que votre dns est bien répertorié.
# Mail
Pour le mail, nous avons choisi d'utiliser postfix et dovecot.
## Installation
Vous devez télécharger le dossier [mail](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.163/mail). Une fois dans ce dossier, vous devez exécuter la commande: 
* sudo docker-compose up -d
## Ajout d'utilisateur
Pour ajouter des utilisateurs, il suffit de faire la commande suivante:
* sudo ./setup.sh email add "user@domain" "password"
## Controle
Pour contrôler et vérifier que votre serveur fonctionne, vérifier que le container tourne bien bien grâce à la commande _sudo docker ps_ . Ensuite, je vous invite à créer un utilisateur et ensuite vous y connecter grâce à Thunderbird pour vérifier que vous parvenez bien à recevoir et envoyer des mails.