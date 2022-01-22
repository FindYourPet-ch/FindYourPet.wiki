

<p align="center">
  <img src="https://user-images.githubusercontent.com/34660483/150584173-f4eaef55-0b0e-4ece-be73-8da07a124248.png">
</p>

Le site est hébergé sur un conteneur Elastic Compute d'Amazone.

Nous avons deux services:
* Sur le port 80/443: le serveur web pour distribuer le site web de FindYourPet
* Sur le port 3000: l'accès à l'API pour récupérer comptes et annonces

La gestion des redirections est effectuée automatiquement par un routeur Traefik.

Tous les conteneurs sont automatiquement créés par le script <i>src/server/docker-compose.yml</i>.