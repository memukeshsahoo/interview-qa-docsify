# C# — Output-based questions

They show a snippet. You say what prints, then **why**. Then a real place it bites.

---

## Q1. Strings and `==`

```csharp
string a = "inc";
string b = "inc";
string c = new string("inc".ToCharArray());
Console.WriteLine(a == b);
Console.WriteLine((object)a == (object)b);
Console.WriteLine(a == c);
Console.WriteLine((object)a == (object)c);
```

**Answer (output):**

```text
True
True
True
False
```

(`(object)a == (object)b` is often **True** because literals are interned — same instance.)

`a == c` is **True** because `string` overloads `==` as value. `(object)a == (object)c` is **False** — different instances.

**Example / why:** intern pool + overloaded `==`.

**Real-world example:** Putting user names in a `Dictionary` keyed by string still works because equality is by value. Do not use `object` reference equality for strings.

**Cross-question:** `ReferenceEquals(a, c)`?

**Cross-answer:**

It returns `false`. Both strings contain the same text, but `c` was created as a separate string object. `ReferenceEquals` asks whether both variables point to the very same object.

---

## Q2. Boxing

```csharp
int x = 1;
object o1 = x;
object o2 = x;
Console.WriteLine(o1 == o2);
Console.WriteLine(o1.Equals(o2));
```

**Answer (output):**

```text
False
True
```

`==` on `object` compares references. Two boxes means two heap objects. `Equals` is overridden on `int` and called virtually, so it compares the value.

**Real-world example:** `ArrayList` of ints — `==` on boxed values fails in tests. `List<int>` does not box.

**Cross-question:** `object.Equals(x, x)`?

**Cross-answer:**

It returns `true`. Passing the integer twice can create two separate boxed objects, but `object.Equals` uses the integer's value comparison. Both boxes contain the number 1.

---

## Q3. `ref` vs copy

```csharp
void Add(int n) { n++; }
void AddRef(ref int n) { n++; }

var a = 1;
Add(a);
Console.WriteLine(a);
AddRef(ref a);
Console.WriteLine(a);
```

**Answer (output):**

```text
1
2
```

**Real-world example:** A helper `Normalize(page)` that does `page = page < 1 ? 1 : page` without `ref` does not change the caller’s page. In APIs, I return a new value instead of using `ref`.

**Cross-question:** `in` parameter?

**Cross-answer:**

An `in` parameter lets the method read the caller's value by reference. The method cannot assign a new value through that parameter, so `n++` fails to compile.

---

## Q4. LINQ deferred

```csharp
var n = 0;
var q = Enumerable.Range(1, 3).Where(_ => { n++; return true; });
Console.WriteLine(n);
_ = q.ToList();
_ = q.ToList();
Console.WriteLine(n);
```

**Answer (output):**

```text
0
6
```

The query does not run until `ToList`. Two enumerations means two runs. `Range(1,3)` has 3 items, and running it twice gives 6.

**Real-world example:** Enumerating an `IQueryable` twice means two SQL calls. I materialize once (`ToList`) if I need two loops.

**Cross-question:** `Count()` then `ToList()` on EF?

**Cross-answer:**

On an EF query, `Count()` asks the database for a count and `ToList()` makes a separate request for the rows. If I already need all the rows and have loaded them into a list, I can read the list's `Count` without another query.

---

## Q5. `async` method without await

```csharp
async Task<int> Get()
{
    return 5;
}
Console.WriteLine(Get().Result);
```

**Answer (output):**

```text
5
```

It still returns a `Task`. The compiler warns you, and you get an extra state machine for no reason.

**Real-world example:** Someone wrote `async Task<User> GetUser() => _cache.User;` — async with no await. I'd change it to `Task.FromResult` or return `User` synchronously.

**Cross-question:** `async void`?

**Cross-answer:**

An `async void` method gives the caller no task to wait for. The caller also cannot catch a later failure by awaiting the method. I return `Task` for ordinary async methods and reserve `async void` for event handlers that require it.

---

## Q6. `string` vs `StringBuilder` identity

```csharp
var s = "a";
s += "b";
Console.WriteLine(s);
```

**Answer (output):** `ab`

`s` now points at a **new** string. `"a"` is unchanged (immutable).

**Real-world example:** Doing `s += line` in a loop for a report gives the right output but is slow. I use `StringBuilder` for the loop.

**Cross-question:** Does `+=` mutate?

**Cross-answer:**

`+=` builds a new string and assigns it back to the variable. If another variable pointed to the old string, it still sees the old text. A `StringBuilder` changes its own contents when I call `Append`.

---

## Q7. `const` vs `readonly` in a trick

```csharp
class A
{
    public const int C = 1;
    public static readonly int R = 1;
}
Console.WriteLine(A.C + A.R);
```

**Answer (output):** `2`

**Real-world example:** Changing `const` in a DLL does not update other assemblies until they rebuild. `readonly` is read at runtime.

**Cross-question:** Can `R` be 2 after static ctor?

**Cross-answer:**

Yes, if `R` is a static readonly field. Its static constructor can set it to 2 when the type is initialized. A `const` value has to be decided during compilation and cannot be reassigned by a constructor.

---

## Q8. Virtual vs `new`

```csharp
class Base { public virtual void P() => Console.Write("B"); }
class D : Base { public override void P() => Console.Write("D"); }
class E : Base { public new void P() => Console.Write("E"); }

Base x = new D();
Base y = new E();
x.P();
y.P();
```

**Answer (output):** `DB`

`override` is polymorphic. `new` only hides the method, and the variable is `Base`, so it prints `B`.

**Real-world example:** A “logging” child method marked `new` never ran when the code held a `Base` reference. Use `override`.

**Cross-question:** `((E)y).P()`?

**Cross-answer:**

It prints `E`. The cast makes the expression an `E`, so C# chooses the method that `E` declared with `new`. When the expression has the base type, the call follows the base type's virtual method instead.

---

## Q9. `finally` and return

```csharp
int F()
{
    try { return 1; }
    finally { Console.Write("F"); }
}
Console.Write(F());
```

**Answer (output):** `F1`

`finally` runs before the value is fully returned to the caller.

**Real-world example:** `Dispose` in `finally` still runs when you `return` from `try`. `using` is that pattern.

**Cross-question:** Exception in `finally`?

**Cross-answer:**

If the `try` block is already throwing an exception, a second exception from `finally` can replace it. That leaves the caller seeing the cleanup failure and losing the original reason the operation failed.

---

## Q10. Nullable

```csharp
int? a = null;
int b = a ?? 3;
Console.WriteLine(b);
Console.WriteLine(a.HasValue);
```

**Answer (output):**

```text
3
False
```

**Real-world example:** `ParentIncidentId ?? 0` looked like “parent 0” in the UI. We showed “none” when `null`.

**Cross-question:** `int b = (int)a` when `a` is null?

**Cross-answer:**

It throws `InvalidOperationException` because the nullable integer has no value to turn into an `int`. I check for a value first, or use a fallback such as `a ?? 0` when zero makes sense.

---

## Q11. `lock` and strings (concept)

```csharp
lock ("incident") { }
```

**Answer:**

It compiles, but it is **dangerous**. An interned string is shared, so another library can lock the same string and deadlock.

**Output:** nothing prints; the trap is the design.

**Real-world example:** Two modules locked `"cache"` and froze the API. The fix is a private `readonly object _gate = new()`.

**Cross-question:** `lock (this)`?

**Cross-answer:**

Other code can hold a reference to the same object and lock it too. That can make my method wait on code I do not control. I use a private lock object so the class owns its own coordination.

---

## Q12. Array covariance

```csharp
string[] s = { "a" };
object[] o = s;
try { o[0] = 1; Console.Write("ok"); }
catch (ArrayTypeMismatchException) { Console.Write("fail"); }
```

**Answer (output):** `fail`

**Real-world example:** Passing `string[]` to a method that takes `object[]` and writes a number. Prefer `IReadOnlyList<string>`.

**Cross-question:** `List<string>` to `List<object>`?

**Cross-answer:**

`List<string>` cannot be assigned to `List<object>`. If that assignment were allowed, someone could add a number through the second reference and break the first list's promise that it contains strings. For reading, `IEnumerable<object>` can represent a sequence of strings.

---

## Q13. Available wallet balance (holds)

```csharp
decimal balance = 1000m;
var holds = new[]
{
    (Amount: 200m, Active: true,  Expired: false),
    (Amount: 100m, Active: true,  Expired: true),
    (Amount: 50m,  Active: false, Expired: false),
};

var available = balance - holds
    .Where(h => h.Active && !h.Expired)
    .Sum(h => h.Amount);

Console.WriteLine(available);
```

**Answer (output):** `800`

Only the 200 hold is active and not expired. 100 is expired. 50 is not active.

**Real-world example:**

`GetWalletBalanceAsync` is `Balance` minus active holds that are not past `ExpiresAt`. Booking create currently counts **all** Active holds, even expired ones. Interviewers like that difference.

**Cross-question:** If Balance was already reduced by the hold?

**Cross-answer:**

Then subtracting holds again would double-count. In NriCare, create-hold does **not** reduce `Balance`. Available must subtract holds.

---

## Q14. Deferred LINQ vs one ToList

```csharp
var n = 0;
var q = new[] { 1, 2, 3 }.Where(x => { n++; return x > 1; });
Console.WriteLine(n);
Console.WriteLine(q.Count());
Console.WriteLine(n);
Console.WriteLine(q.Sum());
Console.WriteLine(n);
```

**Answer (output):**

```text
0
2
3
5
6
```

`Where` does not run until I call `Count` or `Sum`, and each of those runs the predicate again over all three items. `Count` keeps 2 and 3, so it prints 2, and `Sum` prints 5. Because `n++` runs before the filter check, it counts every item on every pass: `n` is 3 after `Count` and 6 after `Sum`.

**Real-world example:**

If I pass an `IQueryable` of wallet rows to `CountAsync` and then `ToListAsync`, that is two SQL calls. Materialize once if I need both.

**Cross-question:** `q.ToList()` first?

**Cross-answer:**

Then `n` would be 3 after ToList (all items visited once), and Count/Sum would be in memory.

---

## Q15. `async` + `Task.Run` around sync SDK

```csharp
async Task<int> CreateOrder()
{
    return await Task.Run(() => 42);
}

Console.WriteLine(CreateOrder().Result);
```

**Answer (output):** `42`

It works, but you only moved blocking work onto the thread pool. The method looks async. Under load those threads still get used.

**Real-world example:**

`RazorpayService.CreateOrderAsync` does `await Task.Run(() => _client.Order.Create(options))` because the Razorpay SDK call is sync. Honest answer: wrap it, but do not pretend it is non-blocking I/O.

**Cross-question:** `.Result` on that in a controller?

**Cross-answer:**

I await the operation in the controller action. Calling `.Result` holds a request thread until the work finishes. If the library call is synchronous and runs through `Task.Run`, that also occupies a worker thread, so I look for a genuinely asynchronous library method.


---

## Additional Questions

### Q16. What is printed?
```csharp
var numbers = new[] { 1, 2, 3 };
var query = numbers.Where(x => x > 1);
numbers[1] = 5;
Console.WriteLine(query.First());
```
**Answer:** `5`.

**Why:** `Where` describes which numbers to keep, but it does not read the array yet. Before `First()` asks it to start, the code changes the second item from 2 to 5. The first number greater than 1 is therefore 5.

### Q17. What is printed?
```csharp
int x = 10;
var a = x;
a++;
Console.WriteLine(x);
Console.WriteLine(a);
```
**Answer:**
```text
10
11
```

**Why:** Assigning `x` to `a` copies the number 10. The two variables can then change independently. `a++` adds one to `a`, so `x` stays at 10 and `a` becomes 11.

### Q18. What is printed?
```csharp
var tasks = Enumerable.Range(1, 3)
    .Select(async x => { await Task.Delay(10); return x * 2; });
var result = await Task.WhenAll(tasks);
Console.WriteLine(string.Join(",", result));
```
**Answer:** `2,4,6`.

**Why:** Each task doubles one input number. `Task.WhenAll` waits for every task and returns the results in the order the tasks were supplied, even if they finish in a different order. Joining those numbers with commas gives `2,4,6`.
