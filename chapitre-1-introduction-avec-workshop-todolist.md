Bonjour à tous,

Aujourd'hui débute notre premier projet Angular2. Nous allons développer une application Angular2

# Pré-requis

Tout d'abord nous devons installer les prérequis

- Installer [Git]() pour effectuer les opérations de versionning
*Si vous êtes sous Linux, vous pouvez faire les lignes suivantes*
```
sudo apt-get update
sudo apt-get install git
```

- Installer [NodeJS](https://nodejs.org/en/), la version LTS (**minimum version : 6**)
*Si vous êtes sur Linux, vous pouvez faire les lignes suivantes*
```
sudo apt-get update
sudo apt-get install nodejs npm
sudo ln -s /usr/bin/nodejs /usr/local/bin/node
sudo ln -s /usr/bin/npm /usr/local/bin/npm
```
Pour vérifier que la bonne version de node est installée sur votre ordinateur vous pouvez taper
`node -v`. Si vous avez une version inférieure à la version 6, vous devez [spécifier la nouvelle version](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions) avec `curl`
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

- Le gestionnaire de paquets NPM installé par défaut avec NodeJS. Pour vérifier si npm est bien installé sur votre ordinateur vous pouvez taper
`npm -v`

Chacun ses goûts, chacun son IDE donc vous pouvez très bien suivre ce tutoriel avec vos préférences.

# Un peu d'histoire

Un peu d'histoire, AngularJS, dans sa première version, a été créé par Misko HEVERY. Il travaillait sur un gros projet pour Google avec beaucoup de front-end. Il a alors vu apparaitre les limites d'un code non structuré :
- Manque de lisibilité
- Manque de réutilisabilité
- Manque d'extensibilité
- Manque de testabilité
- ...

Il a alors décidé de créer son framework JavaScript. Lors de la refactorisation de son application pour Google avec son framework, cette dernière était passé de 17 000 lignes de code à 1 500. C'est une énorme différence.

## Dans quel contexte utiliser Angular2 ?

Angular permet de faciliter la création d'application dites SPA (Single Page Application).

Il permet une navigation très fluide et rapide au sein du site via un système de routage, et de gestion des pages directement côté client.

Angular nous permettra de développer plus rapidement et d'obtenir un code propre, maintenable et lisible.

## Quelles sont les différences avec Angular 1.5 ?

- Angular 1.5 était basé sur le scope, adieu le scope dans Angular 2 et bienvenue aux composants et aux directives.
- Les injections de dépendances. Afin de maintenir le code et le principe DRY (Do not Repeat Yourself) l'injection de dépendance une vrai souplesse entre nos composant
- EcmaScript 6 : bienvenue à la programmation orientée objets grâce au mots clé `class`, `extends`, `implements` et `super`


## Qu'est-ce que le Typescript ?

Nous utilisons désormais Typescript afin de générer des fichiers Javascript propre et conforme à la norme ES6.
TypeScript est Open Source et développé par Microsoft en 2012.

Il permet notamment l'ajout de types statiques, apporte une programmation orientée objet notamment avec les classes, interfaces et même d'héritage.

# Installation de notre projet avec Angular CLI

**Angular CLI** (Command Line Interface), permet de lancer le serveur et de générer automatiquement un squelette d'application.

Nous devons installer Angular CLI de manière globale sur notre ordinateur pour pouvoir le réutiliser ensuite.
```
sudo npm install -g angular-cli
```

*Si vous êtes sous Ubuntu, n'hésitez pas à utiliser la commande `sudo` si vous obtenez des erreurs de permissions*

On utilise donc notre nouvelle commande ng pour créer notre projet qui va créer un dossier spécifique.

```
ng new workshop-todo
```

*NB : L'installation peut durer plusieurs minutes*

Nous pouvons voir le squelette de l'application Angular2 créée, vous pouvez donc ensuite accéder à ce projet.

# Lancement du serveur

Vous pouvez effectuer un test et voir si votre application squelette fonctionne correctement.

```
ng serve
```
Vous pouvez ensuite aller à l'adresse [http://localhost:4200](http://localhost:4200) afin de vérifier le bon lancement du serveur.
Félicitations, vous avez réussi la première étape, vous pouvez être fiers de vous.

# Architecture de l'Application

Maintenant que tout est en ordre, on va découvrir ensemble l'architecture de notre dossier et éclaircir tout ça.

- **e2e** : "end to end" dossier de tests
- **node_modules** : dossier qui contient toutes les librairies utilisées par votre application Angular2 (souvent installées via npm)
- **src** c'est votre dossier source dans lequel nous allons travailler, nous allons y revenir plus en détail par la suite
- **README.md** fichier de description de votre projet
- **angular-cli.json**
- **karma.conf.js** fichier de configuration pour les tests unitaires
...
- **package.json** fichier d'information de vos dépendances pour une installation via npm, évite de push le dossier **node_modules** sur git.

# Modèle

## Créer notre premier modèle

On va créer notre modèle Todo afin de définir ses attributs

Avant tout commande avec **angular-cli**, nous vous conseillons d'arrêter votre serveur avec la commande `Cmd+C`
```
ng generate class Todo
```
qui va générer une classe Todo.

Nous pouvons ensuite lui affecter les attributs suivants

- id
- title
- complete

```
export class Todo {
	id: number;
	title: string = '';
	complete: boolean = false;
}
```

Vous pouvez voir que les attributs sont typés (TypeScript oblige). Par défaut nous avons défini `complete` à `false`.

Nous devons importer ensuite notre modèle dans un nouveau composant.

# Composant

## Explications

D'après la documentation officielle, un composant contrôle une partie de l'écran appelée la vue.

Ce que l'on voit à l'écran lorsque le serveur est lancée c'est le fichier **index.html**

Ce qui nous intéresse dans ce fichier c'est le sélecteur
`<app-root>` qui fait appel à ce que l'on appelle une directive... Pour le coup, cette directive est un Composant ! Ne vous inquiétez pas, nous verrons les directives plus en détail par la suite.

**Allons explorer le fichier `app.component.ts`**

Vous pouvez voir la définition du composant principal avec le sélecteur associé.

*NB : Si vous changer le nom du sélecteur `app-root` votre page HTML ne trouvera pas le composant associé !*

**Allons explorer app.component.html**

Il s'agit de la vue liée au composant `app.component.ts`. Elle assigne l'attribut / variable `title` à cette vue. Nous pouvons appeler cette variable dans notre vue avec la syntaxe suivante :

```
{{title}}
```

N'hésitez pas à modifier l'attribut `title` de votre composant, vous verrez que **si votre serveur est lancé**, toute modification en direct sera visible grâce au système de **live reload** de **angular-cli** !

Dès à présent, vous pouvez arrêter votre serveur avec la commande `Cmd+C`

## Créer notre premier composant

Nous allons créer notre composant avec Angular CLI

```
ng generate component todo
```

ou alors `ng g c todo` si vous êtes un fainéant.

Cette ligne de commande vous permet de générer 4 fichiers et de mettre à jour le module principal :
```
installing component
  create src/app/todo/todo.component.css
  create src/app/todo/todo.component.html
  create src/app/todo/todo.component.spec.ts
  create src/app/todo/todo.component.ts
  update src/app/app.module.ts
```

**Allons dans notre nouveau composant `todo.component.ts`**

Nous allons maintenant faire en sorte que notre composant s'affiche sur notre écran.

Nous devons donc créer un sélecteur pour notre composant, par exemple :
`app-todo`

Nous pouvons voir que notre composant a été importé dans notre module `app.module.ts`.

????
Déclarer ce composant dans la propriété **bootstrap** de notre décorateur **@NgModule**.
????

### Fonctionnalités du composant

Nous devons importer notre modèle dans le composant :

```
import { Todo } from '../todo';
```

Nous allons créer une variable dans notre composant qui permettra de faire une liaison bi-directionnelle entre ce composant et la vue associée.
```
newTodo: Todo = new Todo();
```
Nous utiliserons cette variable en paramètre pour certaines méthodes telle que `addTodo()`.

Nous allons maintenant créer une première fonction de type CRUD pour ajouter un nouveau **todo** ainsi qu'une fonction pour récupérer l'ensemble de nos **todos**.
- addTodo(this.newTodo)
- getTodos()

Une fois ces fonctions définies, nous allons **appeler le service correspondant** pour chaque méthode.

En effet, il existe une règle d'or avec Angular2, d'après la documentation officielle, **les liaisons de données se font uniquement avec les services**.

Vous allez aussi voir qu'une fonction par défaut est présente, il s'agit de **ngOnInit()**, c'est une bonne pratique Angular2 de la laisser par défaut et de vérifier son implémentation dans notre classe.

```
export class TodoComponent implements OnInit { ... }
```

# Création d'un service

Grâce à angular-cli vous pouvez ajouter facilement un nouveau service grâce à la commande suivante :
```
ng generate service Todo
```

Vous avez maintenant les fichiers suivants qui sont générés :
```
installing service
  create src/app/todo.service.spec.ts
  create src/app/todo.service.ts
  WARNING Service is generated but not provided, it must be provided to be used
```

Comme vous pouvez le lire, nous devons **fournir** le service afin de pouvoir l'utiliser, nous allons le faire plus tard.

## Définition des méthodes dans notre service

Nous pouvons dès à présent coder nos méthodes pour jouer avec notre liste de **todos**.

*NB : N'ayant pas d'API ou de base de données locales, nous allons utiliser un tableau de todos comme propriété de notre Service.*

Exemple dans **todo.service.ts**

```
todos: Todo[] = []
```

*NB : N'oubliez pas d'importer le modèle.*

Nous allons à présent créé nos méthodes de services.
N'oubliez pas de les typer comme le veut TypeScript.

```
addTodo(todo: Todo): TodoService{ }

deleteTodoById(id: number): TodoService { }

updateTodoById(id: number, values: Object = {}): Todo {}

getTodoById(id: number): Todo { }

getTodos(): Todo[] { }
```

Pour cette méthode `updateTodoById()`, nous souhaitons simuler une requète API de type [PATCH](http://stackoverflow.com/questions/24241893/rest-api-patch-or-put#answer-24241955) (remplacement partiel), et non PUT (remplacement complet).

Dans cette fonction nous allons donc utiliser la méthode [Object.assign()](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Object/assign) qui permet de copier les valeurs correspondantes d'un objet sur un autre objet cible.

Exemple :
```
updateTodoById(id: number, values: Object = {}): Todo {
  let todo = this.getTodoById(id);
  if (!todo) {
    return null;
  }
  Object.assign(todo, values);
  return todo;
}
```

N'oubliez pas d'importer le modèle et n'hésitez pas à utiliser des méthodes tel que [splice](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array/splice), [filter](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array/filter) pour le `getTodoById()`, ou [push](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Array/push) pour intéragir avec votre tableau de **todos**.

Bien suivre l'avancement sur notre live.

*NB : N'oubliez pas d'utiliser `return this` pour retourner le service associé quand c'est nécessaire*

## Injecter le service dans le composant

Pour pouvoir utiliser notre service, vous devez avant tout l'importer dans votre composant, puis l'injecter dans le provider de votre décorateur `@Componant` et enfin l'injecter dans le constructeur de votre composant cible.

```
import { TodoService } from './todo.service';
```

```
providers: [TodoService]
```

```
constructor(private todoService: TodoService) { }
```

## Utiliser les services dans les méthodes de notre composant

Nous allons à présent utiliser notre service dans notre constructeur de telle manière pour les méthodes correspondantes :

```
this.todoService.addTodo(this.newTodo);
```

*NB: Pensez bien à réinitialiser la variable `newTodo` après l'ajout de celui au tableau avec `addTodo()`, cela sera utile plus tard avec la liaison bi-directionnelle !*

# Template et gestion des événements

À présent, nous allons modifier le template (la vue) correspondant au composant.
L'objectif est d'afficher une liste de notre tableau de **todos** puis, de pouvoir intéragir avec chaque **todo**.

Nous allons donc mettre en place une **gestion des événements** avec l'utilisateur.

Nous allons créer un champ de saisie `input` et y intégrer une **liaison bi-directionnelle** pour modifier une donnée instantanément sur notre template.

```
<input placeholder="Que voulez-vous faire prochainement ?">
```

## Two-way data binding

Nous allons donc utiliser le texte écrit dans notre champs de saisie pour créer un lien avec notre composant.

C'est ainsi que naquit **ngModel**.

Voici un exemple d'utilisation de **ngModel** pour créer une liaison bi-directionnelle :

```
<input [(ngModel)]="newTodo.title" >
```

Nous créons donc un lien avec l'objet indiqué du composant lié à notre vue.

*NB : Attention, d'après la documentation officielle, il faut vérifier que `FormsModule` soit bien importé, dans le module principal par exemple.*

## Gestion d'un événement

Nous allons maintenant détecter l'intéraction avec un utilisateur soit via le clavier `keyup.enter` ou simplement `click`

Exemple :
```
<input placeholder="Nouveau todo ?" [(ngModel)]="newTodo.title" (keyup.enter)="addTodo()">
```

### Utilisation de directives structurelles (ngFor ngIf)

Maintenant il faut pouvoir lister les différents **todo** au sein de notre vue. Pour cela, nous allons utiliser une boucle afin d'afficher dynamiquement et simplement chaque **todo** contenu dans notre tableau de **todos**.

Avant cela, afin d'éviter toute erreur, nous allons vérifier la taille du tableau **todos** avec la **directive structurelle ngIf**.

Ensuite nous allons utiliser la **directive structurelle ngFor** pour chaque ligne.

```
<li *ngFor="let todo of todos">
  <label>{{ todo.title }}</label>
</li>
```

*NB : Attention, todos fait appel à la méthode défini dans votre composant `get todos()`*

Vous pouvez dès à présent lancer votre serveur pour avoir un premier aperçu.

# Fin du chapitre

Félicitations, vous avez vu l'ensemble des fonctionnalités de bases de Angular2.

Dans le prochain chapitre, nous aborderons le principe des routes dans une application Angular2, la récupération de données avec le protocole HTTP et les formulaires.

Maintenant, vous devez réussir le challenge lié à ce workshop pour continuer l'aventure en suivant les consignes du challenge sur [cette page](http://vps351058.ovh.net/livecoding/ng2-chapitre1).

Bon courage !
