# Technologies

[Listes des technologies](https://github.com/FindYourPet-ch/FindYourPet/wiki/Choix-technologiques)

### Étapes d'installation

1. Installer la version minimale de [npm](https://docs.npmjs.com/getting-started)
2. Installer la version minimale [node](https://nodejs.org/en/download/)
3. Installer la dernière version de [docker](https://docs.docker.com/engine/install/)

### Ajout des .env

Vous devez maintenant ajouter tous les .env aux différents endroits du projet.
Respectez l'infrastructure décrite ci-dessous.

Architecture global du projet pour les _.env_ :
```
FindYourPet
│
└─── src
     │    
     └─── backend
     │    │
     │    └─── database
     │         │   .env
     │         │   docker-compose.yml
     │         │
     │         ├───data
     │         │    └───postgres
     │         │           01-init.sh
     │         .env
     |         [...]
     │    
     └─── frontend
            .env
            [...]
```

#### .env du backend

Contenu:
```
JWT_KEY=secret
JWT_EXPIRATION=15m
```

#### .env du frontend

Contenu:
```
VUE_APP_ROOT_API="http://localhost:3000"
VUE_APP_I18N_LOCALE=fr
VUE_APP_I18N_FALLBACK_LOCALE=fr
```


#### .env de la base de donnée
Le .env de la base de données étant sensible certains champs ne seront pas indiqué.
Si vous souhaitez les obtenir, contactez-nous via l'adresse email: contact@findyourpet.ch

Contenu censuré:
```
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
PGADMIN_PORT=8081

POSTGRES_USER=<user>
POSTGRES_PASSWORD=<password>

APP_DB_USER=<username>
APP_DB_PASS=<password>
APP_DB_NAME=findyourpet_db

PGADMIN_DEFAULT_EMAIL=<exemple@exemple.ch>
PGADMIN_DEFAULT_PASSWORD=<password>
```