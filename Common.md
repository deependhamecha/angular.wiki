# To Create a component

- Create a folder
- Create a component file

```js
import { Component } from '@angular/core';

@Component({
  selector: `my-c`,
  templateUrl: `./my-c.html`
})
export class MyComp {
  
}
```
and specify it in `declarations`

or 

```sh
ng g c MyComp
```

# Inline HTML
use `template` instead of `templateUrl` for inline.

# Place Angular Component not via element but via attribute
```html
<div my-c></div>
```

```js
selector: '[my-c]'
```

# Place Angular Component via class
```html
<div class="my-c"></div>
```

```js
selector: '.my-c'
```

# Interpolation
`{{variableName}}`

# Inner HTML
```
<p [innerText]="variableName"></p>
```

To Change Interpolation syntax
```ts
@Component(
  ...,
interpolation: [`[`, `]`]
)
```

**Reserved interpolation characters**
```
/^\s*$/
/[<>]/
/^[{}]$/
/&(#|[a-z])/i
/^\/\//
```

# Event

```
<button (click)="methodName()">Click me</button>

methodName() {
  console.log("Clicked me");
}
```

If you want event object then pass `$event` to the argument list and `event` as the parameter.

You can cast the element target depending on the type of element.
```
(<HTMLInputElement>event.target).value;
```

## Two way binding
`[(ngModel)]="name"`

In your module
```js
imports: [FormsModule]
```



## ngStyle
```
[ngStyle]="myStyle"
```

```
myStyle = {backgroundColor: "red"}
OR
myStyle = {backgroundColor: getColor()}
```

## ngClass

```css
.online {
  color: blue;
}
```
```html
<p [ngClass]="{online: getBooleanValue()}">Dude</p>
```

## ngFor

```html
<my-c *ngFor="let myc of mycs"></my-c>
<p *ngFor="let a of array">{{a}}</p>
```

> If you need index then `*ngFor="let a of array; let i=index"`

## @Input
`@Input` takes in input.

```js
@Input name: string;
```

```html
<my-c name="'Deepen'" />
```

If you want to alias it, use `@Input('myname') name: string;` then `<my-c myname="'Deepen'" />`

## @Output

`@Output` exports a value.

```js
@Output getName: new EventEmitter<string>;
```

```js
getName.emit(name+' Dhamecha');
```

# Local Reference
```html
<input type="text" [value]="name" (input)="changeName($event)" #mydude />
<i>{{mydude.value}}</i>
```
or you can also pass it to a method argument
or you can also access directly from component using `@ViewChild()`.