# Vue

Vue est le framework utilisé pour le frontend de FindYourPet.

Il permet de facilement créer un site modulaire et single page grâce à l'utilisation de components ainsi que de vue-router.

Les différents components sont séparés en deux packages : Le package "views" pour les composant qui seront liés à des routes et le package "components" qui réunis les composants plus petits.
 
## i18n (internationalization and localization)

Nous avons utilisé le plugin de Vue "i18n" pour que le site soit disponible en plusieurs langues. 

Le site se cale sur la langue du navigateur de l'utilisateur et est selectionable dans le header.

Une autre avantage est que les strings sont tous contenus dans des fichiers JSON et sont donc modifiables et traduisibles facilement.

## JWT Token

Nous utilisons un JWT token pour communiquer avec le backend et gérer les droits sur certaines routes.

Il s'obtient via la route "/login". Il est utilisé pour authentifier l'utilisateur et sécuriser les routes qui la demandent tel que profil.

Le JWT est stocké dans un cookie, Et une variable "isConnected" est stockées dans un store pour gérer le menu

## API

La communication avec le backend est en grand partie gérée dans le fichier "apicalls.js" qui réunit tout les appels à l'api.

## Gestion d'erreurs

Les erreurs renvoyées par le backend sont traitées dans un fichier "errors.js". Il sert surtout à gérer les traductions des messages d'erreur.

## Vérification des entrées utilisateur

Toutes les entrées utilisateur sont vérifiées au niveau des inputs mais aussi avant d'être envoyées à l'api pour éviter des erreur.

## CSS

Le style du site est fait en CSS pur nous n'avons pas utilisé de frameworks supplémentaires
