# Shadowing DOM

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
