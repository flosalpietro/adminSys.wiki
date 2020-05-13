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
sudo docker run -dit --network <nom du reseau> --ip 172.16.1.3 <nom> (l'ip dépend évidemment du réseau que vous avez créé)
###  soa interne
Il faut build une image sur base du dossier confDnsIntResystit pour ce faire : 
docker build -t <nom> onfDnsIntResystit
Ensuite, vous devez créer le container de la sorte:
sudo docker run -dit --network <nom du reseau> --ip 172.16.1.4 imdnsint(l'ip dépend évidemment du réseau que vous avez créé)