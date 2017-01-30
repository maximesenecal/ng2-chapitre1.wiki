Bonjour à tous,

Aujourd'hui débute notre premier projet Angular 2. Nous allons développer une application Angular 2

# Pré-requis

Tout d'abord nous devons installer les prérequis

- Installer NodeJS, la version LTS

Pour vérifier si node est bien installé sur votre ordinateur vous pouvez taper 
`node -v`

- Le gestionnaire de paquets NPM installé par défaut avec NodeJS
Pour vérifier si node est bien installé sur votre ordinateur vous pouvez taper 
`npm -v`

Chacun ses goûts, chacun son IDE donc vous pouvez très bien suivre ce tutoriel avec vos préférences.

# Pourquoi utiliser Angular 2 ?

## Dans quel contexte utiliser Angular 2 ?

Angular 2 permet de créer ce que l'on appelle des SPAs.

...
...

## Quelles sont les différences avec Angular 1.5 ?

Angular 1.5 était basé sur le scope, adieu le scope dans Angular 2 et bienvenue aux composants.


## Qu'est-ce que le Typescript ?

Nous utilisons désormais Typescript afin de générer des fichiers Javascript propre et conforme à ES6.

...
...

# Installation de notre projet avec Angular CLI

Angular CLI (Command Line Interface), permet de lancer le serveur et de générer automatiquement un squelette d'application.

Nous devons installer Angular CLI de manière global sur notre ordinateur pour pouvoir le réutiliser ensuite.
`npm install -g angular-cli`

*Si vous êtes sous Ubuntu, n'hésitez pas à utiliser la commande `sudo` si vous obtenez des erreurs de permissions *

Une fois l'installation terminée (celle-ci peut durer plusieurs minutes), vous pouvez créer un dossier de destination spécifique pour suivre ce workshop.
`sudo mkdir workshop-angular2` puis `cd workshop-angular2`

On utilise donc notre nouvel commande ng pour créer notre projet.

`ng new workshop-todo`

Nous pouvons voir le squelette de l'application Angular 2 créée, vous pouvez donc ensuite accéder à ce projet.

# Lancement du serveur

Vous pouvez effectuer un test et voir si votre application squelette fonctionne correctement.

`ng serve`

Félicitation, vous avez réussi la première étape, vous pouvez être fier de vous.