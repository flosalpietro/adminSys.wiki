(Le nom du réseau interne créé est resint)
# Web
## Web externe
### www.wt1-10.ephec-ti.be
Il faut build une image sur base du dossier confWebExtwww pour ce faire : 
docker build -t <nom> confWebExtwww
Ensuite, vous devez créer le container de la sorte:
docker run -d -p 80:80 <nom>
###  b2b.wt1-10.ephec-ti.be
Il faut build une image sur base du dossier confWebExtb2b pour ce faire : 
docker build -t <nom> confWebExtb2b
Ensuite, vous devez créer le container de la sorte:
docker run -d -p 80:80 <nom>
##  web interne
### local.woodytoys.be
Il faut build une image sur base du dossier confWebInt pour ce faire : 
docker build -t <nom> confWebInt
Ensuite, vous devez créer le container tout en le mettant de la réseau privé(expliqué plus bas) que nous avons créé:
docker run -dit --network <nom du reseau> --ip 172.16.1.1 <nom> (l'ip dépend évidemment du réseau que vous avez créé)
# dns
## dns externe
Il faut build une image sur base du dossier confDnsExtResystit pour ce faire : 
docker build -t <nom> confDnsExtResystit
Ensuite, vous devez créer le container de la sorte:
docker run -d -p 53:53/udp <nom>
## dns internes
### résolveur
Il faut build une image sur base du dossier confResolvResystit pour ce faire : 
docker build -t <nom> confResolvResystit
Ensuite, vous devez créer le container de la sorte:
docker run -dit --network <nom du reseau> --ip 172.16.1.3 <nom> (l'ip dépend évidemment du réseau que vous avez créé)
###  soa interne
Il faut build une image sur base du dossier confDnsIntResystit pour ce faire : 
docker build -t <nom> onfDnsIntResystit
Ensuite, vous devez créer le container de la sorte:
docker run -dit --network <nom du reseau> --ip 172.16.1.4 imdnsint(l'ip dépend évidemment du réseau que vous avez créé)
# Database
Il faut d'abord build une image sur base du dossier db pour ce faire:
docker build -t <nom> db
Ensuite, vous devez créer le container de la sorte:
docker run -d -p 3306:3306 <nom>
# Client
## dig
Il vous faut télécharger l'image depuis internet grâce à cet commande :  sudo docker pull tutum/dnsutils . Ensuite vous devez créer le container de la sorte : docker run -dit --network <nom du reseau> --ip 172.16.1.5 tutum/dnsutils (l'ip dépend évidemment du réseau que vous avez créé)
## curl
Il vous faut télécharger l'image depuis internet grâce à: docker pull curlimages/curl
Ensuite, il vous faut lancer un container curl et lui spécifier l'adresse de l'hôte comme ceci:
docker run -it --name clientcurl --network <nom du reseau> --ip 172.16.1.6 --rm  curlimages/curl:7.70.0 -L -v  172.16.1.1:80 (les ip dépendent évidemment du réseau que vous voulez créer)
# Création du réseau interne
Pour créer le réseau interne, vous devez exécuter cette commande : docker network create --driver bridge --subnet=172.16.1.0/24 --gateway=172.16.1.254 <nom du reseau> (les ip dépendent évidemment du réseau que vous voulez créer)

