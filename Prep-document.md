

## Angular Intro Agenda:
* [Install dev machine article](https://noam.hashnode.dev/installing-a-node-js-dev-machine)
* Install Angular.
```sh
npm i -g @angular/cli
```
  
* Create Angular Project
```sh
ng new angular-intro
```  

* review the `package.json` file
* Review angular project file structure
* Create angular components, and routes.
* Style using Angular Material
* Create an in browser todo app, using local storage
* Deploy it to the web



# start demo

**Play with  Toggle screencast mode**

1. Start with angular site
2. goto cli url - https://angular.io/cli


3. Explain about the Readme file - and the github repo
4. Review package.json
   1. dependencies
   2. start
5. Review structure
6. delete app.html - while keeping the route-outlet.
7. Add some header

## Add Components and Routes
1. Create component (explain the shell problem vs cmd - it can happen)
   1. home
   2. todo
2. Add routes
3. add links

```ts
const routes: Routes = [
  { path: "", component: HomeComponent },
  { path: "todo", component: TodoComponent }
];
```
```html
<nav>
  <button routerLink="/">Home</button> |
  <button routerLink="/todo">Todo</button>
</nav>
``` 

3. adjust use hasd
```ts
imports: [RouterModule.forRoot(routes,
  {useHash:true}
)],
```

## Add Material Angular
https://material.angular.io/
1. Review the changes it has done to the files
2. **RESTART ANGULAR ENGINE**
3. Add toolbar 
4. Style the buttons
5. Add the spacer:
```css
.spacer {
    flex: 1 1 auto;
  }
```

```html
<span class="spacer"></span>
```

```css
  background-color: #f0f0f0
```
6. Add background to the app

7. create card for todo.
8. Update margin
9. Add list



# Center card:
    display: flex;
    justify-content: center;

# bind data between html and code
1. add member `title`
2. Add html for it - and explain {{}}


# data structures
```ts
export interface Task {
    title: string;
    completed: boolean;
}
```
```ts
  tasks: Task[] = [
    { title: "Task a", completed: false  },
    { title: "Task b", completed: true },
    { title: "Task c", completed: false  }
  ];
```

```ts
console.log(tasks);
```

```html
<ul>
    <li *ngFor="let task of tasks">
        {{task.title}} 
    </li>
</ul>
```
# Add checkbox - SAVE POINT BEFORE
```html
<mat-checkbox [value]="task.completed">
```

Show the one one way binding problem

## Import forms module 
1. app module
```ts
import { FormsModule } from '@angular/forms';
```
```ts
  imports: [
    BrowserModule,
    FormsModule,
    AppRoutingModule
  ],
```


```ts
<p>
    <input [(ngModel)]="newTaskTitle" />
</p>
```


# Add Task button
```ts
addTask() {
    this.tasks.push({ title: this.newTaskTitle });
    this.newTaskTitle = '';
  }
```

```html
<button (click)="addTask()">Add Task</button>
```

# If statement
<button (click)="addTask()" *ngIf="newTaskTitle">Add Task</button>

## Conditional styiling
```ts
[style.color]="task.completed?'green':''"
```
# Save
```ts
  save() {
    localStorage.setItem("tasks", JSON.stringify(this.tasks));
  }
```
# load
```ts
  ngOnInit(): void {
    const data = localStorage.getItem("tasks");
    if (data)
      this.tasks = JSON.parse(data);
  }
```

https://fonts.google.com/icons

# Add Totals

```html
<div>Total: {{tasks.length}}</div>
<div>Completed: {{getCompletedCount()}}</div>
```

```ts
getCompletedCount() {
    return this.tasks.filter(task => task.completed).length;
  }
```

# Deploy
1. open github and show how to expose pages from docs
2. Set the build command:
```json
"build": "ng build --output-path docs --base-href /delmealso/",
```

See:
https://github.com/noam-honig/angular-intro/deployments

This takes a few minutes sometimes