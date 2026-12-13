# vcc-labs
## TP1
### Checkpoints
#### Etape 1
1) Une machine virtuelle est une machine logicielle disposant des mêmes proprités qu'une machine physique ( processeur, mémoire , disque, os ...). Elle est hébergée sur une machine hôte dont elle utilise une partie des ressources physiques, tout en étant isolée des autres VMs préssentes. La communication entre la VM et l'hôte ainsi que la gestion de la VM se fait via un hypserviseur.
2)  Avantages de la virtualisation dans un environnement professionnel:
  - La compromission d'une VM n'induit pas la compromission des autres => plus de sécurité
  - La mutualisation des ressources => meilleure utilisation du matériel disponible

3) de notre point de vue en tant qu'utilissateurs on dispose de 2 cas d'usage:
   - soit la vm est directement hébergée sur la machine physique qu on utilise ( cas du tp1) dans quel cas on n'observe pas de différnce réelle mis à part l'établissement de la connexion ssh (qui n'est pas obligatoire)
   - soit la vm est hébergée sur le cloud et la on peut observer des différences puisque la connexion se fait à distance. On pourrait avoir plus de latence, dépendre de la qualité du réseau... Par contre, la VM reste accessible depuis n'importe quel poste et ses ressources ne dépendent pas de celles de notre ordinateur.

#### Etape 2
1) Un conteneur docker est un environnement d'exécution isolé qui regroupe une application et tout ce dont elle a besoin ( bibliothèques, dépendances, configs). Il est créé à partir d'une image et géré par le moteur Docker.
2) L'isolation dans une machine virtuelle se fait au niveau matériel: chaque VM embarque son propre OS et repose sur l'hyperviseur. En contrepartie, l'isolation d'un conteneur se fait au niveau du noyau : les conteneurs partagent le noyau de l'OS hôte.
3) Les conteneurs sont adaptés au Cloud car sont légers, portables et rapides à démarrer. Ce qui permet de déployer et de multiplier une appli avec toutes ses dépendances sur n'importe quel serveur.

#### Etape 3
1) un Dockerfile est préférable à la config manuelle car il décrit l'env sous forme de code: la construction est automatique et reproductible ( même résultat sur toute machine).
2) une image docker est un modèle figé qui contient tout ce qu'il faut pour exécuter une appli ( dépendances, config, appli ...). Elle est construite à partir du dockerfile et ne change pas une fois créée. Un conteneur est une instance en cours d'exécution de cette image ( on peut créer plusieurs conteneurs indépendants à partir d'une même image).

#### Etape 4
1) Docker Compose est préférable au lancement manuel car il permet de démarrer, arrêter et reconstruire tous les conteneurs d’une application en une seule commande (docker compose up / down). De plus, la configuration de tous les services d'une application est regroupée dans un fichier donc on a moins de commande à saisir, moins d’erreurs et un déploiement reproductible.
2) docker-compose.yml décrit les services de l’application et leur configuration. C'est le fichier sur lequel Docker Compose s'appuie pour créer et lancer les conteneurs.
3) Docker Compose atteint ses limites dès qu’on sort d’une seule machine donc quand on doit répartir les conteneurs sur plusieurs machines.
## TP2
### Checkpoints
#### Etape 1
1) Le réseau privé permet aux VM au sein de ce même réseau de communiquer entre elles tout en étant isolés des autres client du Cloud. Le routeur externe relie le réseau privée au réseau publique. Il sert de passerelle pour que les VM accèdent à Internet (NAT) et permet de les rendre joignables depuis l'extérieur grace aux IP flottantes.
2) Un fournisseur Cloud propose de nombreuses catégories de ressources pour offrir un maximum de flexibilité à ses utilisateurs. Son offre est découpée en brique indépendantes : calcul, stockage et réseau. Chaque client peut alors composer l'infrastructure adaptée à ses besoins. Ce découpage permet aussi au fournisseur de gérer la facturation par type de ressources.
3) Un paquet envoyé depuis l'extérieur a pour destination l'IP flottante associée à la VM. Il traverse Internet depuis le réseau externe du Cloud jusqu'au routerdefault. Le routeur remplace alors l'IP flottante par l'adresse privée de la VM . Il transmet ensuite le paquet via son interface 192.168.10.1 sur le réseau net-discovery. Avant d'atteindre la VM, le paquet est filtré par le groupe de sécurité.
   
#### Etape 2

1) Pour se connecter en SSH à une nouvelle VM, il faut :
   
               1- La placer sur un réseau privé relié au routeur externe
               2- Lui associer un groupe de sécurité autorisant SSH (TCP 22)
               3- Créer une paire de clés à la création de l'instance et télécharger la clé privée
               4- Lui associer une IP flottante
               5- Lancer depuis la machine hote : ssh -i nom_cle.pem <login>@<IPflottante>

3) Adresse IP privée : C'est l'identité de la VM au sein du réseau privé, utilisée pour communiquer avec les autres VM et avec le routeur. Elle n'est pas joignable depuis Internet. Dans la connexion SSH, c'est la destination finale du paquet une fois qu'il est entré dans le réseau privé.
   
    Adresse IP flottante : c'est une adresse publique, gérée par le routeur et associée logiquement à une VM. C'est le point d'entrée depuis l'extérieur car la machine hote se connecte à cette adresse et le routeur traduit l'IP flottante en IP privéee de la VM.

    Groupe de sécurité : Une sorte de firewall appliquée directement à la VM. Un ensemble de règles qui autorisent ou bloquent des flux. Le traffic entrant étant bloqué par défaut, il doit contenir une règle autorisant TCP sur le port 22 pour que la connexion SSH soit acceptée.

4) Openstack distingue les adresses IP privées et les adresses IP flottantes publiques pour économiser les adresses publiques tout en assurant la connectivité réseau. Les machines virtuelles communiquent entre elles grace à leurs adresses privées et peuvent accèder à Internet via le routeur utilisant le NAT. Une IP flottante est attribuée uniquement aux machines virtuelles qui doivent etre accessible depuis l'extérieur.

#### Etape 3

1) Les security groups agissent comme un pare-feu au niveau de chaque machines pour autoriser ou bloquer certains flux. Puisque l'IP flottante permet de se connecter à la VM depuis l'extérieur, cela peut compromettre la sécurité de la machine. Il faut donc établir la liste des flux autorisés (par exemple SSH sur port 22 ou hello-api sur port 5000) et bloquer tout le reste.
2) Une requete HTTP envoyée depuis l'ordinateur vers l'application hello-api (http://<Ipflottante>:5000) traverse le réseau Internet jusqu'au routeur du réseau dans lequel se trouve la VM qui hébérge l'application. Le routeur effectue un NAT (IP flottante->IP privée de la VM) et transmet une requete sur le réseau privé. La requete ensuite atteint la VM si et seulement si le groupe de sécurité autorise le traffic TCP entrant sur le port 5000.

#### Etape 4 

1) Une image officielle est un modèle de système (par exemple Ubuntu) fourni et maintenu par le fournisseur cloud. Elle est générique, ne contient pas de donnée utilisateur et n'est liée à aucune VM. Elle sert pour créer de nouvelles instances.

    Un snapshot , en contree partie est une copie de l'état d'une VM existante à un instant donné, avec ses logiciels, sa configuration et ses données. Il est créé par l'utilisateur et sert à sauvegarder, restaurer ou dupliquer cette VM.

2) Le redimensionnement d’une VM permet de modifier ses ressources (CPU, RAM, disque) selon les besoins, sans recréer la machine ni perdre ses données et sa configuration. On peut donc augmenter les ressources lors d’un pic pour garder de bonnes performances, puis les réduire quand la demande baisse pour réduire les coûts, car on paie ce qu'on utilise.
3) Un administrateur système part d’un snapshot quand la nouvelle machine doit reprendre la configuration d’une machine existante (environnement, paquets, configuration). C’est le cas pour dupliquer un serveur, créer un environnement de test identique à la production ou restaurer rapidement un état connu. Il gagne du temps et évite les erreurs de reconfiguration.

    Si la machine n’a pas de rapport avec l’existante ou demande beaucoup de modifications, il vaut mieux partir d’une image vierge, plus propre et sans héritage inutile.
   

## TP3
### Checkpoints

### Etape 1
<img width="902" height="542" alt="architecture drawio" src="https://github.com/user-attachments/assets/4b06d7be-4f2a-4748-89dd-17034ac89069" />
### Etape 2

1) La VM connectée à Internet joue deux rôles dans notre architecture :
   - Elle héberge le frontend (calc-service) qui permet aux utilisateurs d'accéder à l'application depuis Internet grâce à son IP flottante.
   - Elle sert de proxy SSH (ProxyJump) pour accéder aux autres VM qui disposent uniquement d'adresses IP privées. On peut donc administrer toutes les VM sans avoir à leur attribuer une IP flottante à chacune.

2) Le fait de répartir les services sur plusieurs VM permet :
   - Une meilleure isolation des services : si une VM tombe en panne, les autres continuent de fonctionner.
   - Une meilleure sécurité puisque seul le frontend est exposé à Internet.
   - Une gestion indépendante des ressources : on peut redimensionner chaque VM en fonction des besoins du service qu'elle héberge.
   - La possibilité de mettre à jour ou de redémarrer un service indépendamment des autres.

### Etape 3

1) Les flux réseau nécessaires dans notre architecture sont :
   - HTTP (TCP) depuis Internet vers le frontend via son IP flottante et le port publié, pour permettre aux utilisateurs d'accéder à l'application.
   - HTTP (TCP) entre le frontend et les services backend (sum, sub, mul, div) via leurs adresses IP privées et leurs ports respectifs. Ces flux sont autorisés uniquement au sein du groupe de sécurité.
   - SSH (TCP 22) depuis la machine hôte vers le frontend, puis du frontend vers les autres VM pour pouvoir les administrer.
   - ICMP entre les VM du même groupe de sécurité pour vérifier la connectivité réseau (ping).

2) Ouvrir tous les ports revient à autoriser des flux dont notre application n'a pas besoin, ce qui augmente les risques d'attaque. En ouvrant uniquement les ports nécessaires et en limitant les sources autorisées, on réduit ces risques. Par exemple, les ports des services backend ne doivent être accessibles que depuis le réseau interne puisque seul le frontend a besoin de communiquer avec eux.

3) Non, Docker Compose permet de déployer plusieurs conteneurs sur une même machine mais ne permet pas de les répartir automatiquement sur plusieurs VM. Dans notre architecture, chaque VM dispose de son propre moteur Docker. Il faudrait donc lancer les services séparément sur chaque VM. Pour automatiser le déploiement des conteneurs sur plusieurs machines, on pourrait utiliser un orchestrateur comme Kubernetes.
