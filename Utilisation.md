Prérequis: [installation de l'environnement](https://github.com/FindYourPet-ch/FindYourPet/wiki/Installation).

Dans tous les cas, il est nécessaire de réaliser la commande suivante pour chaque projet:

```bash
$ npm install
```

# Backend
> Toutes les commandes, sauf indications contraires, sont exécutée depuis src/backend

Installer les dépendances
```bash
$ npm install
```

Démarrer la base de données (depuis le dossier backend/database)
```bash
$ docker-compose up
```

Démarrer le serveur
```bash
$ npm run start
```

# Frontend

> Toutes les commandes, sauf indications contraires, sont exécutée depuis src/frontend

Installer les dépendances
```bash
$ npm install
```

Servir le projet
```bash
# compiles and hot-reloads for development
$ npm run serve

# compiles and minifies for production
$ npm run build

# compiles and hot-reloads for development with production value
$ npm run serve -- --mode=production
or
$ vue-cli-service serve --mode=production 
```