# DevOps-labs

## Checkpoints

### TP 1 : Déployer une application sur Kubernetes

#### Etape 1 :

1) VM-K8s est le master dans l'architecture mise en place . Concrètement, il héberge le Control Plane (API Server, Scheduler, etcd et Controller Manager). Contrairement aux nœuds workers, le master ne fait pas tourner l'application : il décide, stocke l'état du cluster et attribue à chaque worker ce qu'il fera tourner. Les workers vont alors chercher les images dans le registry et font tourner les conteneurs via containerd.

2) Le registry et le master sont séparés pour ne pas mélanger les rôles. Le registry est un service de stockage des artefacts dont tous les nœuds dépendent. S'il était sur le master, une panne ou une surcharge de l'un affecterait l'autre. Séparé, on peut aussi le redimensionner ou le remplacer indépendamment.

3) install_k8s_master.sh -> Ce script installe sur le master containerd , kubelet , kubeadm et kubectl. Il lance ensuite kubeadm init, qui génère les certificats et démarre les composants du Control Plane dans des Pods du master. Sans ces étapes, il n'y aurait ni API Server pour recevoir les commandes, ni etcd pour stocker l'état.

    install_k8s_worker.sh -> Les workers reçoivent containerd, kubelet et kubeadm, mais ils ne font pas encore partie du cluster.

    kubeadm join ... -> Cette commande contient un token et l'empreinte du certificat du master. Avec elle, le kubelet du worker s'enregistre auprès de l'API Server. C'est pour ça que kubectl get nodes affiche ensuite les workers.

    Calico (install_k8s_master_network.sh) : le plugin réseau (CNI) -> donne une IP à chaque Pod et permet aux Pods de nœuds différents de communiquer. Sans lui, les nœuds restent en état NotReady.

#### Etape 2 :

1) Un Deployment est une déclaration de l'état désiré : l'image à lancer et le nombre de replicas. On ne déploie pas directement un Pod car, si le Pod est supprimé ou plante, il faut le recréer à la main. Avec le Deployment, on applique le principe de l'Autonomic Computing : la boucle de réconciliation fait toujours converger le cluster vers l'état désiré.

2) Une image Docker est un artefact figé qui contient le code de l'application et ses dépendances. Un Pod est la plus petite unité déployable de Kubernetes : il fait tourner un ou plusieurs conteneurs créés à partir d'une image. Le Deployment est le manifest qui déclare le nombre de replicas (de Pods) et le modèle des Pods, notamment l'image à utiliser. Lien entre les trois : le Deployment crée et maintient les Pods, et chaque Pod exécute un conteneur lancé à partir de l'image.

3) La réconciliation consiste à comparer en continu l'état désiré à l'état réel et à corriger l'écart. Le responsable est le Controller Manager. Le Scheduler choisit le nœud, et le kubelet lance le Pod.

#### Etape 3 :

1) L'IP d'un Pod est interne au cluster : elle n'est pas joignable depuis l'extérieur et est aussi éphémère. Chaque fois qu'un Pod est recréé, le nouveau Pod a une nouvelle adresse IP. Il serait donc très difficile pour un utilisateur de suivre ces adresses. Le Service fournit à la place un point d'accès stable vers les Pods.

2) Grâce au selector du Service (app: calculator-calc), qui correspond au label posé sur les Pods par le template du Deployment. Le Service transmet les requêtes à tous les Pods qui portent ce label. Ensuite, comme c'est un NodePort, le même port est ouvert sur toutes les machines du cluster : sur chaque machine, kube-proxy redirige ce qui arrive sur ce port vers un Pod du Service, et Calico transporte la requête jusqu'au nœud où il tourne.

3) targetPort (80) = le port où le conteneur écoute. port (80) = le port du Service dans le cluster. nodePort (30xxx) = le port ouvert sur chaque nœud pour l'accès depuis l'extérieur.


#### Etape 4 :

1) calc-service utilise un NodePort car ce service doit être accessible depuis l'extérieur par les utilisateurs (c'est notre frontend ici). Les autres services ne sont pas utilisés directement par l'utilisateur mais par calc-service. Ils utilisent donc un Service de type ClusterIP, qui leur permet d'être accessibles de manière stable à l'intérieur du cluster (c'est le backend).

2) Chaque Service a un nom. Le DNS interne de Kubernetes traduit http://<nom_service>:<num_Port>  en l'adresse IP stable du Service, qui transmet ensuite la requête à un des Pods. Le frontend n'a donc pas besoin de connaître l'adresse IP des Pods.

3) L'IP d'un Pod est éphémère. Au premier redémarrage, rolling update ou changement d'échelle, elle change, et le frontend appellerait une adresse qui n'existe plus. Le Service permet un accès stable aux Pods.

### TP 2 : Le pipeline CI/CD

#### Etape 1 :

1) Jenkins est le logiciel qui automatise et orchestre les étapes du pipeline. Il pousse les images Docker, construites à partir du code de l'application, sur le Registry : d'où la nécessité de pouvoir communiquer avec VM-Registry. Il doit ensuite envoyer les manifests Kubernetes à l'API Server (kubectl apply) pour que ces images soient déployées : d'où la nécessité de pouvoir communiquer avec VM-K8s.

2) Jenkins orchestre le pipeline CI/CD. À chaque nouveau commit: il récupère le code depuis Git, construit les images Docker, les publie sur le Registry, puis déclenche le déploiement sur Kubernetes. Si une étape échoue, il arrête le pipeline et le signale.

#### Etape 2 :

 1) La récupération du code (git clone) et la construction des 5 images (docker build), plus le déclenchement lui-même, que nous faisions nous-mêmes en lançant les commandes. Après la partie 3 s'ajoutent le docker push et le kubectl apply.

2) Le stage échoue, le build est marqué en échec et le pipeline s'arrête : les étapes suivantes (push, deploy) ne sont pas exécutées. Rien n'est déployé, l'application reste sur la version précédente, et l'erreur est visible dans la sortie console de Jenkins.

3) Il faut d'abord rendre Jenkins joignable depuis Internet, avec une IP publique et son port ouvert, pour que GitHub puisse l'appeler. Ensuite, dans GitHub, on ajoute un webhook pointant vers http://<IP_Jenkins>:<port>/github-webhook/, qui sera appelé à chaque push. Enfin, dans le job Jenkins, on active le déclencheur par webhook GitHub à la place du polling.

#### Etape 3 :

1) Jenkins doit disposer d'un accès à l'API Kubernetes pour pouvoir déployer automatiquement l'application sur le cluster. Concrètement, Jenkins exécute la commande kubectl apply pour transmettre les manifests à l'API Server de VM-K8s. Le fichier jenkins-kubeconfig contient les informations et le token nécessaires pour s'authentifier auprès du cluster. Sans cet accès, Jenkins pourrait construire et publier les images sur le Registry mais pas les déployer.

2) On distingue deux parties dans notre pipeline :
   - CI (Continuous Integration) : récupération du code source depuis GitHub (git checkout), construction des 5 images Docker (docker build) et publication de ces images sur VM-Registry (docker push).
   - CD (Continuous Delivery / Deployment) : déploiement automatique de l'application sur le cluster Kubernetes (kubectl apply) à partir des images disponibles dans le Registry. Dans notre cas, puisqu'il n'y a pas de validation manuelle avant le déploiement, on parle de Continuous Deployment.

3) Le parcours d'une modification du code source est le suivant :
   - Git / GitHub : le développeur modifie le code source et pousse son commit sur le dépôt distant (git push).
   - Jenkins : détecte la modification grâce au polling SCM (toutes les 5 minutes environ) et déclenche automatiquement le pipeline décrit dans le Jenkinsfile.
   - Git : Jenkins récupère la nouvelle version du code source.
   - Docker : Jenkins construit les 5 images Docker à partir des Dockerfiles (docker build).
   - Docker Registry : Jenkins publie les images construites sur VM-Registry (docker push).
   - Kubernetes : Jenkins transmet les manifests à l'API Server de VM-K8s (kubectl apply).
   - Controller Manager : si le modèle des Pods du Deployment a été modifié, Kubernetes déclenche la mise à jour des Pods pour faire converger l'état réel vers le nouvel état désiré.
   - Scheduler : attribue les nouveaux Pods aux différents workers du cluster.
   - Kubelet / containerd : récupèrent les images depuis le Registry et lancent les nouveaux conteneurs.
   - Service Kubernetes : permet aux utilisateurs de continuer à accéder à l'application Calculator sans changer d'adresse.

