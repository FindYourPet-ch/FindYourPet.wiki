<p align="center">
  <img src="https://user-images.githubusercontent.com/34660483/150645149-17c95763-1b65-42ca-be11-22c436033e80.png">
</p>

# CI
## Workflow
.github/workflows/ci-backend.yml

## Déclenchement 
A chaque push / pull request sur _develop_ et _main_

Le workflow exécute les test end-to-end ainsi que les tests des services du backend. 

# CD
## Workflow
.github/workflows/deoplyment.yml
## Déclenchement 
À chaque push sur la branche _main_.

Le workflow du déploiement continu fonctionne en deux parties:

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