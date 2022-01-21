# CI
## Workflow
.github/workflows/ci-backend.yml

# CD
## Workflow
.github/workflows/deoplyment.yml
## Déclenchement 
À chaque push sur la branche _main_.

Le workflow du déploiement continu est simple. 

![workflowCICD](https://user-images.githubusercontent.com/34660483/141260373-99289e65-c04c-4575-a5b1-ae2ac828841a.png)

Il est constitué de deux parties:

* **Docker**
  * Connexion à DockerHub
  * Build des images (frontend et backend)
  * Push des images sur DockerHub
* **SSH**
  * Création du fichier de permission
  * Connexion au serveur AWS 
  * Lancement du script deploy.sh sur le serveur AWS.

> deploy.sh se charge de stopper les conteneurs frontend et backend existant pour les redémarrer avec une image fraîchement pull.
> ```
>#!/bin/sh
>
>cd FindYourPet
>
>docker kill frontendfyp
>docker kill backendfyp
>
>docker rm frontendfyp
>docker rm backendfyp
>
>docker rmi findyourpet/frontendfyp
>docker rmi findyourpet/backendfyp
>
>docker-compose up -d frontend
>docker-compose up -d backend
>```