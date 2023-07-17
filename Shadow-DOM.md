![ViewEncapsulation](https://github.com/deependhamecha/angular/assets/6953779/7ea39eeb-03a3-4077-9d09-363c23c264eb)

When you write CSS, it will create `p[_ngcontent_blabla]` element for `<p>`.

To modify this behvaiour, write in `@Component`

Default
```js
encapsulation: ViewEncapsulation.Emulated
```

Remove shadowing DOM
```js
encapsulation: ViewEncapsulation.None
```

Native to device
```js
encapsulation: ViewEncapsulation.Native
```
