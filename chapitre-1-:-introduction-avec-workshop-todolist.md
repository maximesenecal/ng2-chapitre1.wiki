Bonjour à tous,

Aujourd'hui débute notre premier projet Angular 2. Nous allons développer une application Angular 2

# Pré-requis

Tout d'abord nous devons installer les prérequis

- Installer NodeJS, la version LTS (dernière version : 6.9.4)

Pour vérifier si node est bien installé sur votre ordinateur vous pouvez taper
`node -v`

- Le gestionnaire de paquets NPM installé par défaut avec NodeJS
Pour vérifier si npm est bien installé sur votre ordinateur vous pouvez taper
`npm -v`

Chacun ses goûts, chacun son IDE donc vous pouvez très bien suivre ce tutoriel avec vos préférences.

# Pourquoi utiliser Angular 2 ?

Angular, dans sa première version, a été créé par Misko HEVERY. Il travaillait sur un gros projet pour Google avec beaucoup de front-end. Il a alors vu apparaitre les limites d'un code non structuré :
- Manque de lisibilité
- Manque de réutilisabilité
- Manque d'extensibilité
- Manque de testabilité
- ...

Il a alors décidé de créer son framework JavaScript. Lors de la refactorisation de son application pour Google avec son framework, cette dernière était passé de 17 000 lignes de code à 1 500. C'est une énorme différence.

Angular permet de faciliter la création d'application ou sites en SPA (Single Page Application). Vous pouvez grâce à Angular créer des SPAs comme Plex, OneCloud, Google Drive, ...

Il permet une navigation très fluide et rapide au sein du site via un système de routage, et de gestion des pages directement côté client. De plus, Angular nous permettra de développer plus rapidement et d'obtenir un code propre, maintenable et lisible.

## Dans quel contexte utiliser Angular 2 ?

Contrairement à jQuery ou encore React, Angular est un framework (cadre de travail). Il est basé sur le concept MVC (Model View Controller) mais on le nomme aussi MVW (Model View Whatever).  

Angular est exclusivement un framework de développement côté client. Il vous permettra de créer des composants (directives avec un template), des directives, ...

Angular s'utilise donc pour créer des application plutôt SPA côté client.

## Quelles sont les différences avec Angular 1.5 ?

Angular 1.5 était basé sur le scope, adieu le scope dans Angular 2 et bienvenue aux composants.

La plus grosse différence entre la version 1 et la 2 est le changement de logique. Dans sa version 1 Angular utilisait JavaScript. Dans la 2, nous découvrons TypeScript.

## Qu'est-ce que le Typescript ?

Nous utilisons désormais Typescript afin de générer des fichiers Javascript propre et conforme à la norme ES6.
TypeScript est Open Source et développé par Microsoft en 2012.

Il permet notamment l'ajout de types statiques, apporte une programmation orientée objet notamment avec les classes, interfaces et même d'héritage.

# Installation de notre projet avec Angular CLI

Angular CLI (Command Line Interface), permet de lancer le serveur et de générer automatiquement un squelette d'application.

Nous devons installer Angular CLI de manière global sur notre ordinateur pour pouvoir le réutiliser ensuite.
`npm install -g angular-cli`

*Si vous êtes sous Ubuntu, n'hésitez pas à utiliser la commande `sudo` si vous obtenez des erreurs de permissions*

Une fois l'installation terminée (celle-ci peut durer plusieurs minutes), vous pouvez créer un dossier de destination spécifique pour suivre ce workshop.
`sudo mkdir workshop-angular2` puis `cd workshop-angular2`

On utilise donc notre nouvel commande ng pour créer notre projet.

`ng new workshop-todo`

Nous pouvons voir le squelette de l'application Angular 2 créée, vous pouvez donc ensuite accéder à ce projet.

# Lancement du serveur

Vous pouvez effectuer un test et voir si votre application squelette fonctionne correctement.

`ng serve`

Félicitation, vous avez réussi la première étape, vous pouvez être fier de vous.

# Architecture de l'Application

Maintenant que tout est en ordre, on va découvrir ensemble l'architecture de notre dossier et éclarcir tout ça.

- **e2e**
- **node_modules** : dossier qui contient toutes les librairies utilisées par votre application Angular 2 (souvent installées via npm)
- **src** c'est votre dossier source dans lequel nous allons travailler, nous allons y revenir plus en détail par la suite
- **README.md** fichier de description de votre projet
- **angular-cli.json**
- **karma.conf.js** fichier de configuration pour les tests unitaires
...
- **package.json** fichier d'information de vos dépendances pour une installation via npm, évite de push le dossier **node_modules** sur git.

# Modèle

## Créer notre premier modèle

On va créé notre modèle Todo afin de définir ses attributs

`ng generate class Todo` qui va générer une classe Todo.
Nous pouvons ensuite lui affecter les attributs suivants

- id
- title
- complete

Nous devons importer ensuite notre modèle dans un nouveau composant.

# Composant

## Explications

D'après la documentation officielle, un composant contrôle une partie de l'écran appelée la vue.

Ce que l'on voit à l'écran lorsque le serveur est lancée c'est le fichier **index.html**

Ce qui nous intéresse dans ce fichier c'est le sélecteur
`<app-root>` qui fait appel à ce que l'on appelle une directive... Pour le coup, cette directive est un Composant ! Ne vous inquiétez pas, nous verrons les directives plus en détail par la suite.

**Allons explorer le fichier `app.component.ts`**

Vous pouvez voir la définition du composant principal avec le sélecteur associé.

*NB : Si vous changer le nom du sélecteur `app-root` votre page HTML ne trouvera pas le composant associé.*

**Allons explorer app.component.html**

Dès à présent, vous pouvez arrêter votre serveur avec la commande `Cmd+V`

## Créer notre premier composant

Nous allons créer notre composant avec Angular CLI
`ng generate component todo` ou alors `ng g c todo` si vous êtes un fénéant.

Cette ligne de commande vous permet de générer 4 fichiers :
- todo.component.ts
- todo.component.spec.ts
- todo.component.html
- todo.component.css

**`app.component.ts`**

Nous allons maintenant faire en sorte que notre composant s'affiche sur notre écran.

Nous devons donc créer un sélecteur pour notre composant, par exemple :
`app-todo`

Ensuite nous devons importer notre composant dans notre module et déclarer ce composant dans la propriété **bootstrap** de notre **@NgModule**

### Fonctionnalités du composant

Nous allons créer un squelette de fonctions de type CRUD dans notre composant :

- addTodo()
- completeTodo(todo)
- updateTodo(todo)
- deleteTodo(todo)
- getTodos()

Une fois ces fonctions définies, nous allons appeler le service correspondant à ces méthodes.

En effet, il existe une règle d'or avec Angular 2, d'après la documentation officielle, **les liaisons de données se font uniquement avec les services**.

# Création d'un service

Grâce à angular-cli vous pouvez ajouter facilement un nouveau service grâce à la commande suivante :
`ng generate service Todo`

Vous avez maintenant les fichiers suivants qui sont générés :
- todo.service.spec.ts
- todo.service.ts

## Définition des méthodes dans notre service

Nous pouvons dès à présent coder nos méthodes pour jouer avec notre liste de todos.

*NB : N'ayant pas de chapitre d'API ou de connexions avec une base de données, nous vous conseillons d'utiliser un tableau de todos comme propriété de votre Service.*

Exemple dans **todo.service.ts**
`todos: Todo[] = []`

*NB : N'hésitez pas à utiliser des méthodes tel que splice, filter, ou push pour intéragir avec votre tableau de todos*

Bien suivre l'avancement sur notre live.

## Injecter le service dans le composant

Pour pouvoir utiliser le service désiré, vous devez avant tout l'importer, puis l'injecter dans le provider et enfin l'injecter dans le constructeur de votre composant cible.

## Utiliser les services dans les méthodes de notre composant

```
this.todoDataService.addTodo(this.newTodo);
```

# Template et gestion des événements

Next, nous allons modifier le template (la vue) correspondant au composant.
L'objectif est d'afficher une liste de notre tableau de **todos** puis, de pouvoir intéragir avec chaque **todo**.

Nous allons donc mettre en place une **gestion des événements** avec l'utilisateur.

Nous allons créé un champ de saisie `input` et y intégrer une **liaison bi-directionnelle** pour modifier une donnée instantanément sur notre template.

## Two-way data binding

Nous souhaitons maintenant utiliser le texte écrit dans notre champs de saisie pour créer un lien avec notre composant.

C'est ainsi que naquit **ngModel**.

Voici un exemple d'utilisation de **ngModel** pour créer une liaison bi-directionnelle :

```
<input [(ngModel)]="newTodo.name" >
```

Nous créons donc un lien avec l'objet indiqué du composant lié à notre vue.

*NB : Attention, d'après la documentation officielle, il faut vérifier que `FormsModule` soit bien importé, dans le module principal par exemple.*

## Gestion d'un événement

Nous allons maintenant détecter l'intéraction avec un utilisateur soit via le clavier `keyup.enter` ou simplement `click`

Exemple :
```
<input placeholder="Nouveau todo ?" [(ngModel)]="newTodo.title" (keyup.enter)="addTodo()">
```


### Utilisation de ngFor

Maintenant il faut pouvoir lister les différents **todo** au sein de notre vue. Pour cela, nous allons utiliser une boucle afin d'afficher dynamiquement et simplement chaque **todo** contenu dans notre tableau de **todos**.
Nous allons utiliser la **directive structurelle ngFor**

```
<li *ngFor="let todo of todos">
```

*NB : Attention, todos fait appel à la méthode défini dans votre composant `get todos()`*
