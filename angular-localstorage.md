![draft](/uploads/89b79589a5bc33f852ed4e427760b846/draft.PNG)

# Angular2 & localStorage
___

Afin de sauvegarder nos données, nous allons utiliser le [localStorage](https://developer.mozilla.org/en/docs/Web/API/Window/localStorage)

`npm install --save angular2-cool-storage`


```JavaScript
// app.module.ts
...
import { CoolStorageModule } from 'angular2-cool-storage';

@NgModule({
  ...
  imports: [
    BrowserModule,
    FormsModule,
    HttpModule,
    CoolStorageModule
  ],
  ...
})
export class AppModule { }
```
```JavaScript
// todo.service.ts
...
import { CoolLocalStorage } from 'angular2-cool-storage';

localStorage: CoolLocalStorage;
private storageKey:string = "UserStorage";

constructor(localStorage: CoolLocalStorage ) {
      this.localStorage = localStorage;
      this.populateTodo();
}

populateTodo(){
    if(this.localStorage.getObject(this.storageKey)){
      this.todos = this.localStorage.getObject(this.storageKey)
    }
}

saveTodo(){
  this.localStorage.setObject(this.storageKey, this.todos);
}
...
```