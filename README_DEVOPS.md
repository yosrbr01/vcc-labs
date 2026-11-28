# DevOps-labs

## Checkpoints

### Etape 1 :

1) VM-K8s est le master dans l'architecture mise en place . Concrètement, il héberge le Control Plane (API Server, Scheduler, etcd et Controller Manager). Contrairement aux nœuds workers, le master ne fait pas tourner l'application : il décide, stocke l'état du cluster et attribue à chaque worker ce qu'il fera tourner. Les workers vont alors chercher les images dans le registry et font tourner les conteneurs via containerd.

2) Le registry et le master sont séparés pour ne pas mélanger les rôles. Le registry est un service de stockage des artefacts dont tous les nœuds dépendent. S'il était sur le master, une panne ou une surcharge de l'un affecterait l'autre. Séparé, on peut aussi le redimensionner ou le remplacer indépendamment.

3) install_k8s_master.sh -> Ce script installe sur le master containerd , kubelet , kubeadm et kubectl. Il lance ensuite kubeadm init, qui génère les certificats et démarre les composants du Control Plane dans des Pods du master. Sans ces étapes, il n'y aurait ni API Server pour recevoir les commandes, ni etcd pour stocker l'état.

    install_k8s_worker.sh -> Les workers reçoivent containerd, kubelet et kubeadm, mais ils ne font pas encore partie du cluster.

    kubeadm join ... -> Cette commande contient un token et l'empreinte du certificat du master. Avec elle, le kubelet du worker s'enregistre auprès de l'API Server. C'est pour ça que kubectl get nodes affiche ensuite les workers.

    Calico (install_k8s_master_network.sh) : le plugin réseau (CNI) -> donne une IP à chaque Pod et permet aux Pods de nœuds différents de communiquer. Sans lui, les nœuds restent en état NotReady.

### Etape 2 :

1) Un Deployment est une déclaration de l'état désiré : l'image à lancer et le nombre de replicas. On ne déploie pas directement un Pod car, si le Pod est supprimé ou plante, il faut le recréer à la main. Avec le Deployment, on applique le principe de l'Autonomic Computing : la boucle de réconciliation fait toujours converger le cluster vers l'état désiré.

2) Une image Docker est un artefact figé qui contient le code de l'application et ses dépendances. Un Pod est la plus petite unité déployable de Kubernetes : il fait tourner un ou plusieurs conteneurs créés à partir d'une image. Le Deployment est le manifest qui déclare le nombre de replicas (de Pods) et le modèle des Pods, notamment l'image à utiliser. Lien entre les trois : le Deployment crée et maintient les Pods, et chaque Pod exécute un conteneur lancé à partir de l'image.

3) La réconciliation consiste à comparer en continu l'état désiré à l'état réel et à corriger l'écart. Le responsable est le Controller Manager. Le Scheduler choisit le nœud, et le kubelet lance le Pod.
