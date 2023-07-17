# Reuse Strategy
If you have a scenario where route is same but just parameter is changing, then component wont reload which means `ngOnInit` wont run again. So, to fix this, you can tell angular not to reuse the component again by specifying this to the component or `app.component.ts`. If you are using it for a specific component then make sure to revert it again on `ngOnDestroy`.
	
```ts
this.router.routeReuseStrategy.shouldReuseRoute = function() {return false;};
```