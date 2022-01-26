Prérequis: [installation de l'environnement](https://github.com/FindYourPet-ch/FindYourPet/wiki/Installation).

# Backend
> Toutes les commandes, sauf indications contraires, sont exécutées depuis src/backend

Installer les dépendances
```bash
$ npm install
```

Démarrer la base de données (depuis le dossier backend/database)
```bash
$ docker-compose up
```

> Des espèces d'animaux peuvent être ajoutées grâce au script FindYourPet/src/server/FindYourPet/init-data.sql
> ```
> INSERT INTO member(firstname, name, email, password, street, "NPA", city, phone, "isAdmin", location)
>VALUES ('Contact', 'FindYourPet', 'contact@findyourpet.ch', '$2a$10$ZbAcQnoqsYweBGODSwXNg.R2imGVpRgMKDcU5EnXNxQyn2erZ1Pr6', 'Rte de Cheseaux 1', 1400, 'Yverdon-les-Bains', >0796132606, true, '0101000020E6100000000000E06FA31A4000000040C3634740');
>
>INSERT INTO species(name)
>VALUES
>    ('{"en":"dog", "fr":"chien", "de":"Hund", "it":"cane"}'),
>    ('{"en":"cat", "fr":"chat", "de":"Katze", "it":"gatto"}'),
>    ('{"en":"bird", "fr":"oiseau", "de":"Vogel", "it":"ucello"}'),
>    ('{"en":"reptile", "fr":"reptile", "de":"Reptil", "it":"rettile"}'),
>    ('{"en":"horse", "fr":"cheval", "de":"Pferd", "it":"pesce"}'),
>    ('{"en":"rabbit", "fr":"lapin", "de":"Hase", "it":"coniglio"}'),
>    ('{"en":"poultry", "fr":"volaille", "de":"Geflügel", "it":"pollame"}'),
>    ('{"en":"hamster", "fr":"hamster", "de":"Hamster", "it":"criceto"}'),
>    ('{"en":"ferret", "fr":"furet", "de":"Frettchen", "it":"furetto"}');
>```    

Démarrer le serveur
```bash
$ npm run start
```

# Frontend

> Toutes les commandes, sauf indications contraires, sont exécutées depuis src/frontend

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