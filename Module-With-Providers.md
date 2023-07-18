Dont know the exact purpose of `ModuleWithProviders` interface but majorly people use it to make a singleton service instance across eager modules and lazy loaded modules.

Suppose, there is

*shared/shared.module.ts*
```ts
@NgModule({
  providers: [CounterService]
})
export class SharedModule { }
```

*shared/counter.service.ts*
```ts
@Injectable()
export class CounterService {
  counter = 0;
}
```

*app.module.ts*
```ts
@NgModule({
  imports: [BrowserModule, SharedModule, routing],
  declarations: [AppComponent, EagerComponent],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

Now, suppose there is a lazy loaded module.

*lazy.module.ts*
```ts
const routes: Routes = [
  { path: '', component: LazyComponent }
];

export const routing: ModuleWithProviders = RouterModule.forChild(routes); // You dont need to re-export it

@NgModule({
  imports: [routing],
  declarations: [LazyComponent],
})
export class LazyModule {}


/* OR ELSE
Doesn't make a difference though, either you do NgModule export or JS module export.
@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule],
  declarations: [LazyComponent],
})
export class LazyModule {}
*/
```