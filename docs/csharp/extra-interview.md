# C# — Extra Interview Questions

## Q1. First vs FirstOrDefault vs Single?

**Answer:**

`First` and `FirstOrDefault` take the first matching item even when more than one exists. With no match, `First` throws and `FirstOrDefault` gives the type's default value, often `null` for an object. `Single` requires exactly one match. For example, I can use `FirstOrDefault` to find the latest order when the customer may have no orders, and `Single` when the record must exist and duplicates indicate a bug.

**Cross-question:** When would you use `Single`?

**Cross-answer:**

I use `Single` when getting zero or multiple matches means something is wrong. For example, a setting that the application requires should have exactly one row. I still use a database uniqueness rule where appropriate, so the database prevents duplicate rows in the first place.

## Q2. What is SelectMany?

**Answer:**

Use `SelectMany` when each item contains a collection and you want all the contents in one sequence. For example, if every order has a list of line items, `orders.SelectMany(order => order.Items)` gives you one sequence of line items from all orders.

**Cross-question:** Is it the same as Select?

**Cross-answer:**

With `Select`, picking the items from each order gives you a sequence containing one list per order. With `SelectMany`, you get the items themselves in one sequence. I would use the second when counting items across all orders.

## Q3. Why avoid multiple enumeration?

**Answer:** If the source is expensive, every enumeration can repeat the work. With EF Core, that can mean multiple database queries. So I materialize once, meaning I load it into a list, when I actually need to reuse the results.
