# Angular — Basic

Components, templates, services. Talk like you built a screen yesterday.

---

## Q1. What is Angular? Different from AngularJS? Different from React?

**Answer:**

Angular is a TypeScript framework for building single-page apps. Out of the box it gives you components, a router, forms, HTTP and DI (dependency injection, where Angular creates services and hands them to you).

AngularJS is the old 1.x version. It is a completely different thing.

React is a UI library, so you pick the rest yourself. Angular comes with a lot more built in.

**Cross-question:** What does “opinionated” mean?

**Cross-answer:**

Angular gives teams a shared set of tools and conventions for things like forms, navigation, and services. If I move from the orders screen to the billing screen, I can expect familiar patterns. There is more to learn up front, but those patterns make it easier to work across the app.

---

## Q2. What is a component?

**Answer:**

A component is a class plus HTML plus CSS. The class holds the data, and the template shows it. The `@Component` decorator is what marks it as a component.

**Cross-question:** Smart vs dumb component?

**Cross-answer:**

A dumb component just has inputs and outputs, with no HTTP. A smart component talks to services and the router. I keep things like list items dumb when I can.

---

## Q3. NgModule vs standalone?

**Answer:**

A standalone component lists the components, directives, and pipes it uses in its own imports. With the older `NgModule` style, a module declares components and supplies those dependencies to them. For example, a standalone sign-in page can import the forms tools directly, which makes its needs easy to see.

**Cross-question:** Do I still need `AppModule`?

**Cross-answer:**

A standalone app can start with `bootstrapApplication` and a root component. Services and routing can be configured as application providers. An existing app may still start through `AppModule`, so I follow its setup when adding a feature.

---

## Q4. Binding types?

**Answer:**

Angular bindings connect what the user sees and does to the component. On a profile form, `{{ name }}` displays the name, `[value]="name"` fills an input, and `(click)="save()"` runs the save method when the button is clicked. With `[(ngModel)]="name"`, changes go both ways, so typing in the field also updates the component's name.

**Cross-question:** `[value]` vs `value` vs `[attr.value]`?

**Cross-answer:**

Use `[value]` to update the input's current value when the component's data changes. A plain `value="Alice"` sets the starting value. Use `[attr.name]` when you need to set an HTML attribute directly. For example, `[attr.aria-label]` can give an icon button an accessible name.

---

## Q5. `*ngIf` / `*ngFor` vs `@if` / `@for`?

**Answer:**

Both add or remove elements from the DOM. Newer Angular prefers `@if` and `@for`. In a list, I always `track` a stable id so Angular can reuse the rows.

**Cross-question:** Why track?

**Cross-answer:**

Tracking by a stable ID helps Angular recognize the same item after it fetches the list again. If order 42 comes back as a new JavaScript object, Angular can still reuse its row. That saves work and helps preserve things like keyboard focus.

---

## Q6. What is a service? How do you inject it?

**Answer:**

A service is a class marked with `@Injectable` that holds logic or HTTP calls. I inject it through the constructor or with `inject()`. `providedIn: 'root'` means there is one instance for the whole app.

**Cross-question:** Provide on a component instead?

**Cross-answer:**

Then each component instance gets its own copy. That is useful for something like a wizard’s local state. I do not re-provide `HttpClient` myself, though.

---

## Q7. CLI commands?

**Answer:**

I use `ng serve` to open the app locally while I edit. `ng generate component` starts a new component with the usual files. I run `ng test` when the project has tests configured, and `ng build` to produce the files that can be deployed.

**Cross-question:** Deploy `ng serve`?

**Cross-answer:**

`ng serve` runs a development server that updates the page as you edit. For a typical Angular single-page app, I run `ng build` and deploy the generated files to a web host that can serve the app's routes.

---

## Q8. Router?

**Answer:**

The router decides what to show for each address. For example, `/orders/42` can open the details for order 42 in the spot marked by `router-outlet`. A `routerLink` lets the user go there from a list while Angular handles the change within the app.

**Cross-question:** `href` vs `routerLink`?

**Cross-answer:**

I use `routerLink` for routes inside the app, such as moving from an order list to an order detail page. Angular swaps the view without loading the entire page again. A normal `href` works well for links like an external help page or a file download.

---

## Q9. Template forms vs reactive forms?

**Answer:**

In a template-driven form, I describe most of the form in HTML. That works well for a small form such as a newsletter sign-up. In a reactive form, I define fields and validation in TypeScript, which makes it easier to add or remove rows and test rules for a larger form.

**Cross-question:** Where do validators run?

**Cross-answer:**

I attach validation rules to the Angular form control so the user can fix a problem right away. For example, an empty email field can show a message as soon as the user leaves it. I enforce the same rule on the server because requests can arrive without going through the form.

---

## Q10. How do you call an API?

**Answer:**

I inject `HttpClient` and call a method such as `get` or `post`. It returns an observable that sends the request when something subscribes. For a read that feeds a page, I can let the template use the `async` pipe so Angular starts listening and cleans up when the page closes.

**Cross-question:** Why not `fetch` in the component?

**Cross-answer:**

`HttpClient` fits into the rest of Angular. For example, I can add an interceptor to attach the same headers to API calls and use Angular's testing tools to supply a fake response. I still check the shape of data at runtime when I cannot trust it, because a TypeScript type does not validate the server's reply.

---

## Q11. What is an interceptor?

**Answer:**

An interceptor runs around requests made through the Angular HTTP client where the interceptor is configured. For example, it can attach a session token to calls to my API or handle an expired sign-in in one place, so every screen does not need to repeat that work.

**Cross-question:** JWT in `localStorage`?

**Cross-answer:**

A lot of apps do it, but an XSS attack can steal it from there. Other options are httpOnly cookies, or keeping it in memory plus a refresh token. Either way, never log the token and never put it in the URL.

---

## Q12. Pipes?

**Answer:**

Pipes change how a value is displayed, like `{{ date | date:'short' }}`. Pure pipes run only when the input changes. Impure pipes run very often, so I avoid them.

**Cross-question:** Pipe vs `{{ format(x) }}`?

**Cross-answer:**

Angular may call a template method more than once as it checks what needs to update on the page. If the method sorts a list, that work can add up. A pure pipe can reuse the previous result when its inputs stay the same, and I can also compute the list ahead of time.

---

## Q13. Change detection in one sentence?

**Answer:**

Angular updates the screen when it thinks the data has changed. Zone.js used to patch timers and HTTP so Angular would know when to check. You can also use signals.

**Cross-question:** What is `OnPush`?

**Cross-answer:**

It tells Angular to check this component less often: only when an input changes by reference, when an event fires, or when a signal or the async pipe says something changed.

---

## Q14. Environment files?

**Answer:**

I use them for things like different API URLs in dev and prod. But anything in the Angular bundle is public, so no real secrets go there.

**Cross-question:** Hide an API key in environment.ts?

**Cross-answer:**

Anything shipped to the browser can be inspected, including environment values in the compiled JavaScript. A public API address is fine there. I keep credentials such as payment provider secret keys on the server and let the browser call my own API.

---

## Q15. Lifecycle: `ngOnInit` vs constructor?

**Answer:**

The constructor is for injecting dependencies. `ngOnInit` is where I start loading data. `ngOnDestroy` is where I unsubscribe and clear timers. `ngOnChanges` runs when inputs change.

**Cross-question:** HTTP in the constructor?

**Cross-answer:**

I avoid it. Inputs are not ready yet, and it makes tests harder. I load in `ngOnInit` (or with signals/resources in the newer style).

---

## Q16. What is a directive?

**Answer:**

A directive adds behavior to an element. Structural directives add or remove DOM. Attribute directives change how an element looks or behaves, like a tooltip.

**Cross-question:** Component vs directive?

**Cross-answer:**

A component has a template; a directive usually does not. Components are the pages and widgets. Directives add extra behavior on top.

---

## Q17. `@Input` and `@Output`?

**Answer:**

With an input, the parent passes data in. With an output, the child raises an event (`EventEmitter` or output()). The parent listens with `(saved)="..."`.

**Cross-question:** Two-way binding on a child?

**Cross-answer:**

An input called `value` plus an output called `valueChange` gives you `[(value)]`. Still, I prefer one-way binding plus events when that is clearer.

---

## Q18. `ngClass` / `ngStyle`?

**Answer:**

They bind CSS classes or inline styles from data. I prefer classes over a big style object.

**Cross-question:** `[class.active]="isOn"` vs `ngClass`?

**Cross-answer:**

For a single on-or-off class, I use something like `[class.active]="isSelected"`. For several classes that depend on different conditions, `ngClass` lets me group them. For example, a row can be both selected and overdue.

---

## Q19. What is `async` pipe?

**Answer:**

It subscribes to an Observable or Promise right in the template, shows the value, and unsubscribes when the view is destroyed.

**Cross-question:** Two `async` pipes on the same HTTP Observable?

**Cross-answer:**

That creates two subscriptions, which can mean two HTTP calls. I use `as` once, or `shareReplay`, or a signal.

---

## Q20. Lazy loading a route?

**Answer:**

It means a page, like admin, is not in the first bundle. `loadComponent` / `loadChildren` loads it only when you navigate there.

**Cross-question:** Why bother?

**Cross-answer:**

Lazy loading can make the first page faster because the browser downloads less code up front. An admin-only screen can load when someone opens it. If the app preloads that route, the browser may fetch it quietly after the first page has loaded.

---

## Q21. What is `CommonModule`?

**Answer:**

It is the old shared module that gives you `ngIf`, `ngFor` and the common pipes. With standalone components and the new control flow, you need it less. But you will still see it everywhere.

**Cross-question:** SharedModule with everything?

**Cross-answer:**

I import the pieces each screen actually uses. A small shared module can be convenient in an older app, but putting unrelated features in one large module makes it harder to see what a screen depends on. For example, a read-only page may need a date pipe and no form tools.

---

## Q22. How do you show a loading spinner?

**Answer:**

I use a `loading` flag, or the status of a resource/signal. In the template: `@if (loading()) { ... }`. I also handle the error and empty states, not only the happy path.

**Cross-question:** Spinner in the interceptor for every call?

**Cross-answer:**

That can flicker. I prefer a loading state per screen for the main data, and a small global one only for long calls if needed.

---

## Q23. What is `router-outlet`?

**Answer:**

It is the place where the router inserts the current page. Child routes can have their own nested outlets.

**Cross-question:** More than one outlet?

**Cross-answer:**

Named outlets exist, but most apps need just one. I do not use named outlets unless the layout really needs something like a side panel route.

---

## Q24. Path `''` vs `**` in the router?

**Answer:**

`''` is the default child or the home route. `**` is the wildcard, for “not found”. The wildcard must come last.

**Cross-question:** Redirect?

**Cross-answer:**

I set up the empty route with `redirectTo: 'home'` and `pathMatch: 'full'`. That redirects the bare site URL to the home page. A URL such as `/orders` can still reach the orders route.

---

## Q25. Why TypeScript with Angular?

**Answer:**

Types catch typos before the code runs. Angular’s templates and DI work well with them. After compiling, the browser still runs plain JavaScript.

**Cross-question:** `any` everywhere?

**Cross-answer:**

Then you have thrown away the benefit. I type my HTTP DTOs. If I truly do not know the type yet, `unknown` is better than `any`.


---
## Additional Questions
### Q26. Signals vs BehaviorSubject?
**Answer:** Signals are Angular’s built-in way to hold reactive state, and they work naturally with templates. BehaviorSubject comes from RxJS and is useful when I need an Observable stream. I pick based on how the data flows, instead of mixing both everywhere.
### Q27. Why use `takeUntilDestroyed`?
**Answer:** It cleans up subscriptions automatically when the component is destroyed. It is safer than keeping a Subject around by hand just for teardown.
### Q28. What should an Angular interceptor not do?
**Answer:** It should not hold business logic for one particular screen. Auth headers, common error handling and other request-level concerns fit well there; feature logic belongs in services and components.
