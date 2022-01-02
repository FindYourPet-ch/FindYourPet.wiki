# Conventions de nommage
Cette page décrit les différentes conventions de nommage à adopter tout au long du développement de l'application.

## JavaScript
Le code de l'application sera écrit et commenté en anglais.

### Packages
Le package racine est nommé _src_ que ça soit pour le projet backend ou frontend
Le nom des sous packages sont un mot en minuscule décrivant le plus précisément possible le rôle du package.
> exemple: adverts, members

### Classes
Les noms des classe sont en PascalCase. Pas d'acronyme sauf si l'acronyme est plus utilisé que le nom complet (URL, HTTP etc..).
> exemple: Product

### Interfaces
Les interfaces respectent la même convention que les classes.
> exemple: Storing

### Méthodes
Les noms de méthodes sont des verbes en camelCase.
>exemple: run(), getBackground()

### Variables
Le nom des variables est concis et en camelCase. Les variables désignées par des lettres (par exemple: 'i' 'j') sont à prohiber sauf pour les index dans les boucles

### Constantes
Les constantes sont en majuscules exclusivement. Les mots sont séparés par des '_'

### Commentaires
TODO

### Tests
Le nom des méthodes de test respecte le format suivant: MethodName_StateUnderTest_ExpectedBehavior

## Github
Le wiki et le readme sont écrit en français et le reste est en anglais.

### Branches
Une convention de nommage des branches à été effectuée dans la [page du wiki](https://github.com/FindYourPet-ch/FindYourPet/wiki/Workflow-Git) dédiée au Gitflow.

### Issues
Les issues sont préfixée par un indicatif sur la partie (backend / frontend) du projet associé.
> Frontend Responsive Menu, Backend Implements user login



