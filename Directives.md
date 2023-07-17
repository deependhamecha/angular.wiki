# Directives

## Assigning value to directive

```html
<div appDude="red"></div>
```

```ts
@Input('appDude') appDude: string;
```

## Get Form Control Value inside Directive

```html
<input type="text" [formControl]="someFormControl" myCustomDirective />
```

```ts
constructor(
  private el: ElementRef,
  private control: NgControl
) {}

ngOnInit() {
  const abstractControl = this.control.control;
  abstractControl && abstractControl.setValidators([Validators.required]);
}
```

## Structural Directive (unless)
```ts
@Input() set unless(condition: boolean) {
    if(!condition) {
        this.vcRef.createEmbeddedView(this.templateRef);
    } else {
        this.vcRef.clear();
    }
}

constructor(private  templateRef: TemplateRef<any>, private vcRef: ViewContainerRef) { }
```