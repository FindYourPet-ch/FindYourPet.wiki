TODO Compléter

# Base de données

PostgreSQL est le moteur de base de données que nous utilisons pour FindYourPet.

Cependant, comme nous souhaitons stocker des géopoints dans notre base de données, nous avons utilisé [PostGis](https://postgis.net/), une extension de PostgreSQL.

Nous avons aouté typeORM à notre backend, c'est lui qui va se charger de créer automatiquement les entités.

## Modèle relationnel  

<p align="center">
  <img src="https://user-images.githubusercontent.com/34660483/150647837-d97d9923-1d04-4ae3-b420-642f3f46dc4f.png">
</p>

Seules les entités suivantes font partie de la "logique métier":
* Adverts
* Members 
* Species

L'entité <i>spatial_ref_sys</i> est automatiquement générée lors de l'activation de PostGis.

L'entité <i>typeorm_metadata</i> est automatiquement générée par typeORM .

## Génération

La base de données est automatiquement créée par le script <i>src/server/docker-compose.yml</i>.

Extrait du docker-compose: 

```
version: "3"
services:
  postgres:
    container_name: postgres
    image: postgis/postgis
    healthcheck:
      test: [ "CMD", "pg_isready", "-q", "-d", "postgres", "-U", "root" ]
      timeout: 45s
      interval: 10s
      retries: 10
    env_file:
    - .env
    ports:
    - "${POSTGRES_PORT}:5432"
    volumes:
    - ./data/postgres:/docker-entrypoint-initdb.d
    networks:
    - postgres

networks:
  postgres:
    driver: bridge
```

> Les fichier .env se situe sur le serveur.

Dans le dossier du volume que nous montons, nous avons le script suivant qui sera automatiquement exécuté:

```
#!/bin/bash
set -e

psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" <<-EOSQL
  CREATE USER $APP_DB_USER WITH PASSWORD '$APP_DB_PASS';
  CREATE DATABASE $APP_DB_NAME;
  GRANT ALL PRIVILEGES ON DATABASE $APP_DB_NAME TO $APP_DB_USER;
EOSQL

psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$APP_DB_NAME" <<-EOSQL
  CREATE EXTENSION postgis;
EOSQL
```
Ce script est chargé de:
* Créer l'utilisateur de findyourpet.
* Créer la base de donnée de findyourpet.
* Activer l'extension PostGis pour la base de donnée de findyourpet.

# Géolocalisation 

Les annonces peuvent être manipulées par plusieurs filtres dont la distance.

Un utilisateur peut choisir d'afficher les annonces situées dans un rayon maximum à partir de l'adresse avec laquelle il s'est enregistré.

## Fonctionnement

Lors de son enregistrement, l'utilisateur entre une adresse (Rue, NPA et localité) qui est ensuite géocodée grâce à l'api [https://api3.geo.admin.ch/](https://api3.geo.admin.ch/). La première adresse retournée par l'api est considérée comme étant l'adresse de l'utilisateur, si aucune adresse n'est retournée pour ses données, nous renvoyons une erreur et l'enregistrement de l'utilisateur échoue.

> Pour s'assurer que l'adresse entrée par l'utilisateur correspondra à celle sera retournée en première par l'api de géocodage, le frontend aide l'utilisateur à entrer une adresse correctement afin qu'il n'y ait pas de mauvaise interprétation. Pour guider l'utilisateur, le frontend utilise également [https://api3.geo.admin.ch/](https://api3.geo.admin.ch/).

La latitude et la longitude de son adresse sont traduites en géopoint qui peut être stocké et manipulé par une base de données PostGis.

Lorsque l'utilisateur effectue un filtre des annonces basé sur la distance, PostGis permet de récupérer les annonces dont les créateurs sont situés à une distance maximale de l'utilisateur qui applique le filtre.

> Pour ce faire, il suffit de faire une jointure entre les annonces et le créateur de ses annonces. PostGis permet ensuite de spécifier une origine est de faire un filtre (where) basé entre l'origine et ls ditance la séparant des géopoints correspondant aux créateurs.

> Concernant la protection des utilisateurs, pour éviter de pouvoir cibler précisément où est ce que les créateurs des annonces habitent, nous n'autorisons pas un filtrage inférieure à 1 kilomètres de rayon. Cette solution n'est probablement pas idéale mais, pour cette première version, elle suffit amplement.
