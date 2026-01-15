## Volume et persistance

Pour orienter la réflexion sur la gestion du stockage et la préservation des données dans un environnement Kubernetes.

• Quel est le rôle d’un volume dans un déploiement Kubernetes ?

• Que signifie la mention storageClassName dans un PVC, et que peut-elle impliquer côté cloud ?

• Que se passe-t-il si le pod MySQL disparaît ?

• Qu’est-ce qui relie un PersistentVolumeClaim à un volume physique ?

• Comment le cluster gère-t-il la création ou la suppression du stockage sous-jacent ?


## Ingress et health probe

Pour explorer la logique d’exposition des services et la manière dont Kubernetes vérifie la disponibilité d’une application.

• À quoi sert un Ingress dans Kubernetes ?

• Quelle différence y a-t-il entre un Ingress et un Ingress Controller ?

• À quoi sert un health probe dans une architecture de déploiement ?

• Quelle est la relation entre le chemin défini dans l’annotation du probe et les routes réellement exposées par l’application ?

• Comment mettre en place un chemin de préfixe (ex. /votre_namespace) dans l’Ingress, et quelle configuration doit être ajustée pour que ce chemin soit correctement pris en compte par l’application ?

• Comment le contrôleur d’ingress décide-t-il si un service est “sain” ou non ?