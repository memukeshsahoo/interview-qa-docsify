# JavaScript — Advanced

Engine, memory, security. Short words, still correct.

---

## Q1. How does the engine run JS?

**Answer:**

The engine parses the code, turns it into bytecode, and interprets it. Then it JIT-compiles the hot functions, meaning it compiles the code that runs a lot into fast machine code while the app is running. If you change object shapes, it may de-optimize that code. Stable shapes help. In a CRUD app, I do not micro-manage this.

**Cross-question:** Hidden class / shape?

**Cross-answer:**

Objects with the same fields in the same order share a shape. If you add fields in random order on a hot path, it can slow things down.

---

## Q2. Memory and leaks in JS?

**Answer:**

The stack is for function calls, the heap is for objects, and the garbage collector (GC) cleans up what is no longer used. Common leaks are globals, caches with no limit, listeners, detached DOM nodes and closures.

**Cross-question:** How do you find a leak?

**Cross-answer:**

I take a heap snapshot in Chrome, compare before and after a navigation, and look for arrays that keep growing and detached nodes.

---

## Q3. Browser event loop vs Node?

**Answer:**

The idea is the same: a call stack, microtasks and tasks. The browser also paints and has `requestAnimationFrame`. Node has some extra phases. For an Angular job, I focus on the browser.

**Cross-question:** `rAF` vs `setTimeout` for animation?

**Cross-answer:**

I use `requestAnimationFrame` for visual changes because it runs before the browser paints a frame. A timer aims for a delay and can run late when the browser is busy. For a moving progress indicator, frame callbacks let me update its position at the right time for each paint.

---

## Q4. Workers — is JS multi-threaded then?

**Answer:**

Workers are extra threads, but with **no DOM** access. They talk to the main thread with messages. `async` does not add threads. Heavy CPU work can go to a worker or to WASM.

**Cross-question:** Angular in a worker?

**Cross-answer:**

A web worker can do work such as sorting a large data set without tying up the page. An Angular component that updates the page still runs on the main thread. I send data to the worker and let the component show the result when it comes back.

---

## Q5. `structuredClone` vs JSON?

**Answer:**

`structuredClone` handles Date, Map and ArrayBuffer. It fails on functions and DOM nodes. Workers use the same mechanism. You can transfer an ArrayBuffer to avoid copying something like 50 MB.

**Cross-question:** Transfer vs copy?

**Cross-answer:**

With transfer, the original buffer is empty afterwards. With copy, you have two copies in memory.

---

## Q6. Proxy?

**Answer:**

A Proxy lets you intercept get and set on an object. Vue 3 uses this. It is slower than a plain object, and some built-ins ignore the traps. So I do not proxy everything.

**Cross-question:** Proxy a Map?

**Cross-answer:**

It is easy to get wrong because of internal slots. I wrap it instead of using a naive proxy.

---

## Q7. `WeakRef`?

**Answer:**

It is a reference that does not keep the object alive. Finalizers run “sometime”, with no promise of when. So I do not put business logic there. I prefer an explicit dispose.

**Cross-question:** Perfect cache?

**Cross-answer:**

A weak reference can stop giving me a value when the garbage collector frees it. I cannot predict when that will happen. For a cache with a known limit, I set a maximum size or an expiry time and handle a missing value by loading it again.

---

## Q8. Tail call / recursion?

**Answer:**

Most engines do not guarantee that a tail call clears the stack. So deep recursion throws. For big trees I use a loop.

**Cross-question:** 10 nodes vs 10,000?

**Cross-answer:**

Recursion can be clear for a small tree. If the data can contain thousands of nested levels, I use a loop and my own stack or queue. That avoids running out of space for function calls on a deeply nested input.

---

## Q9. XSS and prototype pollution?

**Answer:**

XSS is when an attacker's script runs on my origin. Common sources are `innerHTML`, `eval` and `javascript:` URLs.

Prototype pollution is when merging an object with `__proto__` ends up changing `Object.prototype`. I use `Object.create(null)` or a safe merge.

**Cross-question:** Is `JSON.parse` enough?

**Cross-answer:**

It does not run code. But if I blindly merge the result, I can still pollute the prototype. So I validate the shape.

---

## Q10. Why no `eval`?

**Answer:**

It runs a string as code. That opens the door to XSS, and it is slower. CSP often blocks it anyway. Instead I use `obj[key]` with an allow-list.

**Cross-question:** Dynamic keys?

**Cross-answer:**

I can read a property with `object[key]`. If the key comes from a user, I first check it against the fields the user is allowed to choose. For a sort menu, that could be `name` and `createdAt`, without turning input into executable code.

---

## Q11. Class fields vs methods vs arrow fields?

**Answer:**

Methods live on the prototype, so they are shared. Arrow fields are created per instance, and their `this` is fixed. I use arrows for callbacks that I pass around.

**Cross-question:** Passing `this.method` to a child?

**Cross-answer:**

Passing `this.method` by itself can lose the object that supplied `this`. If the method uses that object, I pass a wrapper such as `() => this.method()` or bind the method once. That keeps the call attached to the right instance.

---

## Q12. Numbers and big ids from .NET?

**Answer:**

JS numbers are doubles, so `long` ids can lose precision. The API should send big ids as **strings**. For money, use integer cents or a decimal library, not plain floats like `0.1 + 0.2`.

**Cross-question:** `0.1 + 0.2`?

**Cross-answer:**

JavaScript's ordinary numbers store many decimal fractions approximately. For example, `0.1 + 0.2` gives `0.30000000000000004`. For money, I use whole minor units such as cents, within the safe integer range, or an appropriate decimal type or library.

---

## Q13. Design a tiny Observable?

**Answer:**

`subscribe` adds a listener and returns an `unsubscribe` function. When I call `next`, I loop over a copy of the listener list, so unsubscribing in the middle of a notify is safe. Cold vs hot is a design choice.

**Cross-question:** vs an array of callbacks?

**Cross-answer:**

The difference is the contract: unsubscribe, error and complete. A plain array of callbacks usually leaks.

---

## Q14. Strict mode details that bite?

**Answer:**

Things that failed silently now throw. `this` is undefined in a plain call. Duplicate parameter names are an error.

**Cross-question:** `'use strict'` in a module?

**Cross-answer:**

Modules are already strict. For example, assigning to a variable that was never declared throws an error even if the module has no `'use strict'` line. The line is mainly useful for older scripts that are not modules.

---

## Q15. Memory barrier / Atomics?

**Answer:**

SharedArrayBuffer plus Atomics is for real threads. It is rare in Angular CRUD apps. I only bring it up if they ask about workers and shared memory.

**Cross-question:** Race on a normal object from two workers?

**Cross-answer:**

Workers normally exchange messages. Those messages can copy a value or transfer ownership of a buffer. Workers only see the same memory if they explicitly share something like a `SharedArrayBuffer`, which is where tools such as `Atomics` become relevant.

---

## Q16. How would you debug a “works in Chrome, fails in old Edge”?

**Answer:**

I check which language features we use against the target in `tsconfig`, and whether we need polyfills. I look at the actual error. I do not just guess “it is the cache”.

**Cross-question:** Optional chaining in an unsupported browser?

**Cross-answer:**

It is a syntax error, so the whole file dies. The bundler must transpile for that target, or we drop that browser.

---

## Q17. Event loop and rendering?

**Answer:**

After tasks run, the browser may do style, layout and paint. Heavy JS blocks paint. So I break up huge loops, use workers, or use `requestIdleCallback` for work that is not urgent.

**Cross-question:** Layout thrash?

**Cross-answer:**

That is when you read layout, write to the DOM, read layout, write… in a loop. The browser has to recalculate again and again. The fix is to batch all the reads, then do the writes.

---

## Q18. `with` statement?

**Answer:**

`with` makes bare names inside a block resolve against an object or surrounding code. A reader may have trouble telling which value is being changed. It is also disallowed in strict mode, so I write the object name explicitly.

**Cross-question:** Still in some old code?

**Cross-answer:**

When maintaining older code that uses `with`, I first check what every name in the block actually refers to. Then I make those references explicit and test the behavior. That avoids accidentally changing a local variable when the original code updated a property.

---

## Q19. How does `this` work in event listeners?

**Answer:**

With a normal function, `this` is the element. With an arrow, it is the outer `this`. Angular templates call handlers with the component as `this`. I do not mix these without thinking.

**Cross-question:** `addEventListener` and remove?

**Cross-answer:**

I must pass the **same** function reference to `removeEventListener`. An inline arrow cannot be removed later.

---

## Q20. Module loading in the browser?

**Answer:**

A `type="module"` script is deferred by default, runs in strict mode, and CORS applies to the file. Classic scripts behave differently. Bundlers hide all this, but I still know it for a tiny page without Angular.

**Cross-question:** Import maps?

**Cross-answer:**

The browser can map `'rxjs'` to a URL. That is handy without a bundler. Most Angular apps still bundle.

---

## Q21. What is a thenable?

**Answer:**

An object with a `then` function. `await` will treat it like a promise. That is how some libraries hook in. The catch is that any ordinary object with a `then` method gets treated the same way, which can be confusing. A `then` that is not a function, like `then: true`, is ignored.

**Cross-question:** Danger?

**Cross-answer:**

Plain JSON from a user can't contain functions, so that part is safe. The real risk is a polluted prototype: if someone manages to add a `then` function to `Object.prototype`, `await` will call it. Another reason not to blindly await unknown objects.

---

## Q22. GC types in one line?

**Answer:**

Modern engines use generational GC: young objects die fast, and old ones are scanned less often. I cannot call `gc()` in production JS. I just drop references.

**Cross-question:** `delete obj.x` vs set null?

**Cross-answer:**

Setting it to null/undefined is enough. `delete` can also change the object's shape and be slower. And for a leak, the real problem is still that something holds on to the whole object.

---

## Q23. How do you keep a SPA from XSS if you must show rich text?

**Answer:**

I use a sanitizer library with an allow-list of tags and no scripts, plus Angular's sanitizer, and I never bypass it. If the product allows it, I prefer markdown over HTML.

**Cross-question:** `innerHTML = userHtml`?

**Cross-answer:**

Assigning user-provided HTML straight to `innerHTML` lets the browser interpret it as markup. For plain comments, I use text rendering. If the app needs rich text, I sanitize it with a trusted library and allow only the markup the feature needs.

---

## Q24. `performance.now` vs `Date.now`?

**Answer:**

`Date.now` is the wall clock, and it can jump. `performance.now` is monotonic, meaning it only moves forward, so it is good for measuring a function. I use it when I actually measure something.

**Cross-question:** Measure in production?

**Cross-answer:**

I collect a small sample of timing data and aggregate it so I can spot slow requests without writing a log entry for every one. For example, a chart of the slowest few percent of page loads can reveal a problem that the average hides.

---

## Q25. What is tail latency in the browser?

**Answer:**

It is not the average click, it is the slow 1%. It comes from things like GC pauses, huge lists, a cold cache, or a third-party script. I look at p95, not only the happy demo.

**Cross-question:** How would you improve a slow list?

**Cross-answer:**

Virtual scroll, track by id, OnPush or signals, less work per row, and fewer watchers. But I profile first, so I am not guessing.


---
## Additional Questions
### Q26. What is event delegation?
**Answer:** Instead of adding a listener to every child, I listen on the parent and check the event target. It is useful for large, dynamic lists.
### Q27. What is a microtask?
**Answer:** Promise callbacks and queueMicrotask run as microtasks. The event loop runs all the microtasks before it moves to the next task, so a huge microtask chain can still block the UI.
### Q28. Why can `JSON.stringify` be a poor deep-clone strategy?
**Answer:** It loses things like undefined, functions, Map and Set, and it changes some special values. For supported data, structuredClone is a better general tool.
