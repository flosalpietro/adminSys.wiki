# Réseau interne
Pour créer le réseau interne, vous devez exécuter cette commande : 
* docker network create --driver bridge --subnet=172.16.1.0/24 --gateway=172.16.1.254 "nom reseau"(les ip dépendent évidemment du réseau que vous voulez créer)
# DNS Internes
Pour nos serveur dns, nous avons choisi d'utiliser bind9
## Résolveur
### Configuration
Pour configurer le résolveur, vous devez télécharger le dossier [confResolvResystit](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.122/confResolvResystit). Une fois, dedans vous y trouverez le fichier [named.conf](https://github.com/flosalpietro/adminSys/blob/master/Config/Vps%20.122/confResolvResystit/named.conf) qui contient la configuration globale du résolveur.
### Installation 
Il faut build une image sur base du dossier [confResolvResystit](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.122/confResolvResystit) pour ce faire : 
* docker build -t "nom de l'image" confResolvResystit 

Ensuite, vous devez créer le container de la sorte: 
* docker run -dit --network "nom du reseau" --ip 172.16.1.3 "nom de l'image" (l'ip dépend évidemment du réseau que vous avez créé)
### Controle
Pour contrôler et vérifier que votre serveur fonctionne, vérifier que le container tourne bien bien grâce à la commande _sudo docker ps_ . Ensuite, je vous invite à vous connecter au client dig grâce à la commande _sudo docker exec -it "nom container" /bin/bash_ . Une fois dedans, je vous invite à tester une requête dig vers le résolveur,  par exemple _dig @172.16.1.3 www.google.com_ 
## SOA interne
### Configuration
Pour configurer le dns interne,  vous devez télécharger le dossier [confDnsIntResystit](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.122/confDnsIntResystit). Une fois dedans, vous y trouverez le fichier [db.woodytoys.be](https://github.com/flosalpietro/adminSys/blob/master/Config/Vps%20.122/confDnsIntResystit/db.woodytoys.be) qui est le fichier de zone interne, ainsi que [named.conf](https://github.com/flosalpietro/adminSys/blob/master/Config/Vps%20.122/confDnsIntResystit/named.conf) qui est le fichier de configuration globale.
### Installation
Il faut build une image sur base du dossier [confDnsIntResystit](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.122/confDnsIntResystit) pour ce faire : 
* docker build -t "nom de l'image" confDnsIntResystit 

Ensuite, vous devez créer le container de la sorte: 
* docker run -dit --network "nom du reseau" --ip 172.16.1.4 "nom de l'image"(l'ip dépend évidemment du réseau que vous avez créé)
### Controle
Pour contrôler et vérifier que votre serveur fonctionne, vérifier que le container tourne bien bien grâce à la commande _sudo docker ps_ . Ensuite, je vous invite à vous connecter au client dig grâce à la commande _sudo docker exec -it "nom container" /bin/bash_ . Une fois dedans, je vous invite à tester une requête dig vers le soa _dig @172.16.1.4 local.woodytoys.be_ 
# Web
Nous avons choisi d'utiliser un serveur apache.
##  Configuration
Pour modifier la configuration du server, vous devez télécharger le dossier [confWebInt](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.122/confWebInt). Une fois dans ce dossier, vous y trouverez un dossier [html](https://github.com/flosalpietro/adminSys/tree/master/Config/Vps%20.122/confWebInt/html)  dans lequel vous pouvez y mettre les pages html que vous shouhaitez.
##  Installation
Il faut build une image sur base du dossier  pour ce faire : 
* docker build -t "nom d'image" confWebInt

Ensuite, vous devez créer le container tout en le mettant de la réseau privé que nous avons créé: 
* docker run -dit --network "nom reseau" --ip 172.16.1.1 "nom image"(l'ip dépend évidemment du réseau que vous avez créé)
### Controle
Pour contrôler et vérifier que votre serveur fonctionne, vérifier que le container tourne bien bien grâce à la commande _sudo docker ps_ . Ensuite, je vous invite à vous connecter au client dig grâce à la commande _sudo docker exec -it "nom container" /bin/bash_ . Une fois dedans, je vous invite à tester le site avec lynx de la sorte _lynx local.woodytoys.be_

# Client interne
## Client dig/lynx
Nous avons choisi d'utiliser un client dig et lynx pour tester le web et les dns
### Installation
Il vous faut télécharger l'image depuis internet grâce à cet commande : 
* sudo docker pull tutum/dnsutils 

Ensuite vous devez créer le container de la sorte : 
* docker run -dit --network "nom du reseau" --ip 172.16.1.5 tutum/dnsutils (l'ip dépend évidemment du réseau que vous avez créé)

Ensuite vous devez rentrer dans le container pour y installer lynx, exécuter les deux commandes dans cet ordre:
* sudo docker exec. -it "nom container" /bin/bash
* apt-get install lynx