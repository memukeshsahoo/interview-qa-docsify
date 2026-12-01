# C# — Intermediate

OOP, generics, LINQ, async. Talk like you use these at work.

---

## Q1. Encapsulation, inheritance, polymorphism, abstraction?

**Answer:**

**Encapsulation:** hide the inner data. Use private fields and public methods.

**Inheritance:** a child type reuses a parent.

**Polymorphism:** I call the same method, and the real type decides what runs.

**Abstraction:** I depend on `IRepository`, not `PostgresRepository`.

**Cross-question:** Inheritance or composition?

**Cross-answer:**

I go with composition first — “has a”. I use inheritance only when it is a real “is a”. Deep class trees get painful. Interfaces plus injected helpers scale better.

---

## Q2. Abstract class vs interface?

**Answer:**

An **interface** is a promise. A type can implement many.

An **abstract class** can hold shared code and fields. A class can have only one parent class.

**Cross-question:** Fields on an interface? Constructor on an abstract class?

**Cross-answer:**

An interface describes what an implementing type can do, such as sending a notification. It cannot have instance fields or an instance constructor. An abstract base class can hold shared state and use a constructor to set it up, such as giving every payment provider the same settings.

---

## Q3. Why generics? Why `List<T>` not `ArrayList`?

**Answer:**

Generics keep types safe at compile time, so mistakes show up when I build. `List<int>` stores ints. Old `ArrayList` stores `object` and boxes ints. I get fewer surprises and better speed.

**Cross-question:** What is a constraint?

**Cross-answer:**

`where T : class, IEntity, new()` — T must be a class, must implement `IEntity`, must have an empty constructor. Then I can call those members on T.

---

## Q4. `IEnumerable<T>` vs `IQueryable<T>`?

**Answer:**

`IEnumerable` runs in memory.

`IQueryable` is an expression tree, which is a description of the query. EF can turn it into SQL.

If I `ToList()` first, then filter, that filter is in memory. If I filter before `ToList()` on a query, it can become a SQL `WHERE`.

**Cross-question:** I put my own C# method inside `Where` on EF. What happens?

**Cross-answer:**

EF often cannot turn it into SQL and throws. Keep the filter simple, or filter in memory after you already narrowed the rows.

---

## Q5. Deferred execution?

**Answer:**

`Where` and `Select` do not run right away. They run when you loop, call `ToList`, or call `Count`. If I change the source before that, results change. If I loop twice, I may hit the database twice.

**Cross-question:** Which LINQ methods run now?

**Cross-answer:**

Methods such as `ToList`, `First`, `Any`, and `Count` ask for a result immediately. On an EF Core query, that normally means a database request. For example, `AnyAsync` checks whether a matching order exists without loading the full list.

---

## Q6. What does async / await actually do?

**Answer:**

`await` means “pause this method until that work finishes, and free the thread for other work”. The compiler builds a state machine for you, which is the code that remembers where to pick up again. I/O like HTTP or SQL does not need a thread sitting and waiting.

**Cross-question:** Why is `async void` bad?

**Cross-answer:**

You cannot await it. Errors can crash the app or just vanish. Only event handlers should use `async void`. Everything else gets `async Task`.

---

## Q7. Deadlock with `.Result` or `.Wait()`?

**Answer:**

It happens when you block a thread while the rest of the async method needs a thread to finish. In old ASP.NET / UI that can deadlock. In ASP.NET Core it is less common, but you still waste a thread-pool thread. Under load the app can stall.

**Cross-question:** Is `.GetAwaiter().GetResult()` OK in `Main`?

**Cross-answer:**

A console app can use `async Task Main` instead. In libraries I keep async all the way. Blocking is a last resort.

---

## Q8. `Task` vs `ValueTask` vs `Thread`?

**Answer:**

A **thread** is an OS worker, and it is expensive.

A **Task** is a piece of work. While it waits on I/O it may use **no** thread.

**ValueTask** avoids extra Task objects when the result is often already there. Do not await a ValueTask twice.

**Cross-question:** Does `await Task.Delay(1000)` block a thread for one second?

**Cross-answer:**

`Task.Delay` sets a timer. If the delay is still running, `await` lets the thread do other work and resumes the method after the timer finishes. `Thread.Sleep` keeps the current thread occupied for the whole second.

---

## Q9. Delegates, Action, Func, events?

**Answer:**

A delegate is a type-safe “pointer to a method”. `Action` returns nothing. `Func` returns a value. An **event** wraps a delegate so outsiders can only subscribe, not fire it or wipe the list.

**Cross-question:** Why not a public delegate field?

**Cross-answer:**

Anyone could set it to null or invoke it. Also, if the publisher lives a long time, remember to unsubscribe, or you leak memory.

---

## Q10. `IDisposable` and `using`?

**Answer:**

If a type holds files, connections, or other cleanup, it implements `IDisposable`. `using` calls `Dispose` even if an error happens.

**Cross-question:** Should I dispose `HttpClient` every call?

**Cross-answer:**

No. That burns through sockets. Use `IHttpClientFactory` and inject `HttpClient`. Do not `new HttpClient()` in a loop.

---

## Q11. `init` and `required`?

**Answer:**

`init` lets you set the property in an object initializer, then it is frozen. `required` means you must set it when you create the object. Nice for DTOs.

**Cross-question:** Auto-property vs backing field?

**Cross-answer:**

An auto-property is enough for a value such as a display name when it needs no extra handling. A backing field gives me a place to store the value when the property must do something before saving it, such as checking that a quantity is zero or greater.

---

## Q12. Extension methods?

**Answer:**

It is a static method that looks like an instance method. The first parameter has `this`. LINQ is built this way.

**Cross-question:** Can they touch private fields?

**Cross-answer:**

No. They are just static methods with nicer syntax. If the type already has the same method, that one wins.

---

## Q13. `var` vs `dynamic`?

**Answer:**

`var` is decided at compile time. Same speed as writing the type.

`dynamic` is decided at run time. Typos only blow up later, when the code runs. I almost never use `dynamic`.

**Cross-question:** Is `var` slower?

**Cross-answer:**

`var` has the same runtime behavior as writing the type explicitly. In `var total = 10;`, the compiler knows `total` is an `int`. With `dynamic`, some checks are postponed until the code runs, so an invalid operation can fail later.

---

## Q14. Equals and GetHashCode for Dictionary keys?

**Answer:**

If two objects are equal, they must have the same hash. Override both. Do not change those fields after the object is in a dictionary.

**Cross-question:** Why do records help?

**Cross-answer:**

Records generate value equality and a matching hash from the main data. Still: do not mutate a record used as a key.

---

## Q15. `lock` basics?

**Answer:**

`lock (obj)` lets only one thread inside. Lock a **private** object. Never lock `this` or a string.

**Cross-question:** Can I `await` inside `lock`?

**Cross-answer:**

C# does not allow `await` inside `lock`. If I need one operation at a time while waiting for asynchronous work, I can use a `SemaphoreSlim` with one slot. I wait with `WaitAsync()` and release it in a `finally` block.

---

## Q16. What are attributes?

**Answer:**

They are like stickers on code: `[HttpGet]`, `[Required]`, `[Authorize]`. They do nothing on their own. Some framework has to read them.

**Cross-question:** `[Obsolete]` vs deleting a method?

**Cross-answer:**

`[Obsolete]` gives callers time to switch to a replacement while the old method still exists. I include the replacement in the message. Deleting the method right away can break any project that still calls it.

---

## Q17. Partial classes?

**Answer:**

It is one class split across several files. Designers and source generators use this so your file is not overwritten.

**Cross-question:** Why does EF like partial?

**Cross-answer:**

The generated file can be replaced, and your extra code stays safe in the other file.

---

## Q18. `nameof` and `$"..."`?

**Answer:**

`nameof(user.Email)` gives the string `"Email"` and stays in sync when the property is renamed with refactoring tools. With interpolation, `$"Hello {name}"` inserts the current value of `name` into a string. The first is useful for naming a field in an error and the second for showing a message.

**Cross-question:** Can I store a `Span<T>` on a class?

**Cross-answer:**

No. `Span<T>` is a `ref struct` and lives on the stack. Use `Memory<T>` for fields and async.

---

## Q19. What is a lambda?

**Answer:**

A lambda is a short function written where I need it. For example, `users.Where(user => user.IsActive)` keeps each user whose `IsActive` value is true. I use it when the rule is short enough to read directly in the call.

**Cross-question:** Closure in a loop?

**Cross-answer:**

The lambda can capture a variable. If you capture the loop index the old `for` way, you can see the last value. Prefer `foreach` and be careful what you capture.

---

## Q20. `IEnumerable` vs `ICollection` vs `IList`?

**Answer:**

`IEnumerable`: can loop. `ICollection`: also Count and Add. `IList`: also index `[0]`. I return the smallest one the caller needs.

**Cross-question:** Why not always return `List<T>`?

**Cross-answer:**

Then callers depend on List methods and can change my data. If I later change to an array, I break them.

---

## Q21. What is covariance in simple words? (`IEnumerable<string>` as `IEnumerable<object>`)

**Answer:**

I can treat a list of strings as a sequence of objects **if I only read**. I cannot do that with `List<string>` as `List<object>` because someone could add a non-string.

**Cross-question:** `in` and `out` on interfaces?

**Cross-answer:**

`out T` means the interface can give values of type `T` to its caller. That lets me read strings from an `IEnumerable<string>` as objects. `in T` means the interface can take values of type `T`, so a handler that accepts any object can also handle a string.

---

## Q22. How do you copy a list without sharing it?

**Answer:**

`list.ToList()` or `[.. list]`. That is a shallow copy. Nested objects are still the same instances.

**Cross-question:** Deep copy?

**Cross-answer:**

A deep copy creates new objects for the pieces that can change. Copying a list of addresses alone still leaves both lists pointing to the same address objects. If I only need the city and postcode for a response, I usually copy those fields into a new result instead of cloning the whole model.

---

## Q23. `async Task` vs `Task.Run` for a database call?

**Answer:**

A real async EF call already frees the thread. Wrapping a sync EF call in `Task.Run` just moves the blocking to the thread pool. I prefer true async APIs.

**Cross-question:** When is `Task.Run` OK?

**Cross-answer:**

For CPU-heavy work you do not want on the request thread, when there is no async API. Not for every SQL call.

---

## Q24. What is a finalizer? Do you write one?

**Answer:**

`~MyClass()` runs some time after GC. I almost never write one. I use `Dispose` and `using`. Finalizers are easy to get wrong and they slow down GC.

**Cross-question:** What if I forget Dispose?

**Cross-answer:**

The resource can leak until GC, or forever if something still holds it. For files and connections, always `using`.

---

## Q25. `string` intern pool — do you care day to day?

**Answer:**

The runtime can reuse some string literals. I do not intern my own strings in app code. I just know that two `"ok"` literals may be the same instance.

**Cross-question:** Why not lock on a string?

**Cross-answer:**

Interned strings are shared. Two parts of the app could lock the same string by accident and deadlock.


---

## Additional Questions

### Q26. What is `IAsyncEnumerable<T>`?
**Answer:** It lets me receive async results one by one with `await foreach`, instead of loading everything first. It is useful for large result sets or paged APIs.

**Cross-question:** When would you prefer it over `Task<List<T>>`?

**Cross-answer:** When the data can be consumed gradually and I do not need the complete list in memory.

### Q27. Why use a `CancellationToken`?
**Answer:** It lets the caller say, “stop this work.” I pass the request token to EF Core, HttpClient, and long-running loops instead of doing work after the client has gone away.

**Cross-question:** Is cancellation automatic?

**Cross-answer:** No. The called method has to observe the token or pass it to an API that supports it.

### Q28. `Dictionary` vs `ConcurrentDictionary`?
**Answer:** A normal dictionary is fine for normal single-threaded access. If multiple threads need to read and update it concurrently, I use `ConcurrentDictionary` or protect the dictionary with a lock.

**Cross-question:** Is ConcurrentDictionary automatically safe for multi-step business logic?

**Cross-answer:**

Individual operations can be thread-safe while a series of operations still has a race. For example, two requests can both check that a key is missing before either adds it. A method such as `TryAdd` makes that individual check and add one operation. A rule that spans several keys may need a separate lock.
