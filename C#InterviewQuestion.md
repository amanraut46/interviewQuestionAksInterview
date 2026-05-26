
# **1. Difference between value and reference types. Is value type always stored on stack?**

* **Value types**: store the actual data (int, struct, bool, double).
* **Reference types**: store a reference (pointer) to data (class, string, object).
* **Myth**: Value types are *always* on stack ❌.

  * They can be stored in **stack** (local variables) or **heap** (if part of an object).

---

# **2. Output of given code**

```csharp
struct Num { public int i; }

class MyProgram {
    static void Main() {
        Num x = new Num();
        x.i = 10;
        Update(x);
        Console.Write(x.i);
    }
    static void Update(Num y) { y.i = 20; }
}
```

➡️ **Output: 10**
Reason: `struct` is a value type → passed **by value** (copy). Update modifies the copy, not original.

---

# **3. Difference between classes and structures. Can structs inherit? When to use?**

* **Class**:

  * Reference type, stored on heap.
  * Supports inheritance, polymorphism, destructors.
* **Struct**:

  * Value type, stored inline.
  * Cannot inherit (but can implement interfaces).
* **When to use structs**: small, immutable, short-lived data (e.g., Point, ComplexNumber).

---

# **4. Purpose of namespaces. Good practice?**

* **Purpose**: Organize code, avoid name conflicts.
* **Good practice**: Split logically (not everything in one namespace).

---

# **5. Is this code correct?**

```csharp
struct Num {
    public const double x = 1.0;
    public Num(double start) {
        x = start;
    }
}
```

❌ **Compile error**
Reason: `const` is compile-time constant, can’t be assigned in constructor.

---

# **6. Will this compile?**

```csharp
double d = 1.11;
int i = d;
```

❌ Error: Cannot implicitly convert double → int.
✅ Fix: `int i = (int)d;` or `int i = Convert.ToInt32(d);`.

---

# **7. Output of this code**

```csharp
int i = 5;
object b = i;
i++;
int c = (int)b;
c++;
Console.Write(i.ToString(), b);
```

Steps:

* `i = 5`, boxed → `b=5`.
* `i++` → `i=6`, but `b` still 5.
* `c=5` → `c++` → 6.
* `Console.Write(i.ToString(), b);` → ignores `b`.

➡️ **Output: 6**

---

# **8. Why lock() only accepts reference types?**

Because `lock` needs a **shared reference** to synchronize across threads.

* Locking on value types → boxing → different objects each time → no synchronization.

---

# **9. How are method arguments passed? Can this change?**

* By default:

  * **Value types** → by value.
  * **Reference types** → reference by value (reference is copied).
* Change using:

  * `ref` → pass by reference.
  * `out` → pass by reference, must assign inside method.
  * `in` (C# 7.2) → pass readonly reference.

---

# **10. Int.Parse vs Int.TryParse**

* `Int.Parse("123")` → returns int, throws exception on failure.
* `Int.TryParse("123", out int n)` → returns `bool` (true/false), safer.

---

# **11. Implicit vs Explicit Conversions**

* **Implicit**: No data loss (safe). Example: `int → long`.
* **Explicit**: Possible data loss, requires cast. Example: `double → int`.

---

# **12. Cast reference types without exception**

Use `as` operator → returns `null` if cast fails:

```csharp
MyClass obj = someObj as MyClass;
if(obj != null) { ... }
```

---

# **13. Why abstract class cannot be instantiated?**

Because it may have **abstract (incomplete) methods** without implementation.

---

# **14. Can you invoke a method from abstract class?**

Yes ✅ — if it has **implemented (non-abstract)** methods.

---

# **15. Interface can only contain method declarations?**

❌ Wrong.

* Interfaces can contain:

  * Methods (no body before C# 8).
  * Properties, indexers, events.
  * Default implementations (since C# 8).

---

# **16. Access modifiers inside interface?**

No ❌ — all members are **public** by default.

---

# **17. Inherit from two interfaces with same method name?**

Yes ✅ — implement both in one method, or explicitly implement per interface.

---

# **18. Two methods with same name & args, but different return type?**

❌ Not allowed in C#. Return type alone is not enough to differentiate.

---

# **19. Overriding vs Overloading**

* **Overriding**: Redefining base class virtual method. (Runtime polymorphism).
* **Overloading**: Same method name, different parameters. (Compile-time polymorphism).

---

# **20. protected internal**

* Accessible within:

  * Same assembly.
  * Derived classes (even in other assemblies).

---

# **21. Shape has only parameterized constructor. Can we do `new Shape()`?**

No ❌ — must define a **parameterless constructor** explicitly.

---

# **22. Override a non-virtual method?**

No ❌ — only methods marked `virtual`, `abstract`, or `override` can be overridden.

---

# **23. new vs override**

* **override**: Changes base class virtual method.
* **new**: Hides base class method (not polymorphic).

---

# **24. Explicitly call static constructor?**

No ❌ — CLR calls it once before first usage.

---

# **25. Override static constructor?**

No ❌ — static constructors cannot be inherited or overridden.

---

# **26. Use `this` inside static method?**

No ❌ — `this` refers to instance, not available in static context.

---

# **27. Static class vs Singleton**

* **Static class**: No instance, only static members.
* **Singleton**: Exactly one instance, controlled access. Can implement interfaces.

---

# **28. Immutable**

Means object cannot change after creation.
Examples: `string`, `System.DateTime`.

---

# **29. Create delegates**

```csharp
public delegate void MyDelegate(string msg);
MyDelegate d = Console.WriteLine;
d("Hello");
```

---

# **30. Delegates: Value or Reference type?**

✅ **Reference type**.

---

# **31. Events vs Multicast Delegates**

* **Delegate**: Points to one or many methods.
* **Event**: A safer wrapper around delegates (only `+=`/`-=` allowed).

---

# **32. Action vs Func**

* **Action<T>** → returns void.
* **Func\<T,TResult>** → returns value.

---

# **33. Lambda expressions**

Anonymous functions:

```csharp
(x,y) => x+y;
```

Used in LINQ, delegates, async code.

---

# **34. Access outside variables in lambda?**

Yes ✅ — lambdas can capture **closures** (outer scope variables).

---

# **35. LINQ**

Language Integrated Query → query collections/DB with SQL-like syntax.

---

# **36. What to do in catch block?**

Log error, handle, rethrow if necessary.
❌ Never silently swallow.

---

# **37. Does this make sense?**

```csharp
try { DoSomeWork(); }
catch(Exception ex){}
catch(StackOverflowException ex){}
```

❌ Wrong — second catch never reachable (StackOverflowException not catchable).

---

# **38. Reflection**

Inspect metadata, types, methods at runtime. Used in ORMs, serialization, testing frameworks.

---

# **39. Generics**

Type-safe data structures, avoid boxing. Example: `List<T>`.

---

# **40. Generic Constraints**

* `where T : class` (reference)
* `where T : struct` (value)
* `where T : new()` (must have default constructor)
* `where T : BaseClass`
* `where T : IInterface`

---

# **41. Force Garbage Collection?**

Yes, with `GC.Collect()`, but ❌ **not recommended** (let CLR manage).

---

# **42. GC Generations**

* Gen 0 → short-lived objects.
* Gen 1 → objects survived Gen 0.
* Gen 2 → long-lived objects.

---

# **43. IDisposable.Dispose**

Dispose unmanaged resources: file handles, DB connections, sockets.

---

# **44. Extend .NET class with your method?**

Yes ✅ — **Extension Methods**.

```csharp
public static class Extensions {
   public static bool IsEven(this int n) => n % 2 == 0;
}
```
# **45. What is the difference between value types and reference types in C#?**

---

# ✅ Answer  

In C#, the distinction lies in **how data is stored and accessed**:

- **Value Types**  
  - Store the actual data directly (usually on the stack).  
  - When assigned or passed to a method, a *copy* of the value is made.  
  - Cannot be `null` unless declared as `Nullable<T>`.  
  - Examples: `int`, `float`, `bool`, `struct`, `enum`.  

- **Reference Types**  
  - Store a reference (pointer) to the actual data (on the heap).  
  - When assigned or passed to a method, the *reference* is copied, so multiple variables can point to the same object.  
  - Can be `null`.  
  - Examples: `class`, `object`, `string`, `array`, `interface`, `delegate`.  

---

### 📌 Code Illustration  

**Value Type Example:**
```csharp
int a = 10;
int b = a;   // Copy value
b = 20;

Console.WriteLine(a); // 10
Console.WriteLine(b); // 20
```
Here, `a` and `b` are independent because the value was copied.

**Reference Type Example:**
```csharp
int[] arr1 = {1, 2, 3};
int[] arr2 = arr1;   // Copy reference
arr2[0] = 10;

Console.WriteLine(arr1[0]); // 10
Console.WriteLine(arr2[0]); // 10
```
Here, both `arr1` and `arr2` point to the same array in memory, so changes affect both.

---

### ⚖️ Key Takeaway  
- **Value types** → independent copies, lightweight, faster.  
- **Reference types** → shared references, flexible, managed by garbage collector.  

---
# **46 What is the difference between managed code and unmanaged code in .NET/C#?**

---

## ✅ Answer  

- **Managed Code**  
  - Code that runs under the control of the **Common Language Runtime (CLR)** in .NET.  
  - CLR provides services like **memory management, garbage collection, type safety, exception handling, and security**.  
  - Examples: C#, VB.NET, F#.  
  - Benefits: safer, easier to maintain, automatic memory cleanup.  

- **Unmanaged Code**  
  - Code that runs **outside the CLR**, directly compiled to machine instructions.  
  - The programmer must handle **memory allocation, deallocation, and error handling** manually.  
  - Examples: C, C++, assembly code, COM components, Win32 APIs.  
  - Benefits: faster execution and more control, but riskier (memory leaks, pointer errors).  

---

## 📌 Code Illustration  

**Managed Code Example (C#):**
```csharp
public class Example
{
    public void ShowMessage()
    {
        Console.WriteLine("This is managed code!");
    }
}
```
- Runs under CLR, memory is automatically managed.

**Unmanaged Code Example (C++):**
```cpp
#include <iostream>
int main()
{
    int* p = new int(10); // manual allocation
    std::cout << *p;
    delete p;             // manual deallocation
    return 0;
}
```
- Programmer must explicitly allocate and free memory.

---

### ⚖️ Key Takeaway  
- **Managed code** → safer, CLR handles memory and runtime services.  
- **Unmanaged code** → faster and more flexible, but requires manual memory management and is prone to errors.  

---

# **47 What is the difference between method hiding and method overloading in C#?**

---

## ✅ Answer  

- **Method Hiding**  
  - Occurs when a derived class defines a method with the same name as a method in the base class.  
  - The derived method *hides* the base class method.  
  - Achieved using the `new` keyword.  
  - Which method gets called depends on the reference type (base or derived).  

**Example:**
```csharp
class BaseClass
{
    public void Show()
    {
        Console.WriteLine("Base Show");
    }
}

class DerivedClass : BaseClass
{
    public new void Show()
    {
        Console.WriteLine("Derived Show");
    }
}

BaseClass obj1 = new DerivedClass();
obj1.Show(); // Output: Base Show

DerivedClass obj2 = new DerivedClass();
obj2.Show(); // Output: Derived Show
```

---

- **Method Overloading**  
  - Occurs when multiple methods in the same class share the same name but differ in **parameter list** (number or type of parameters).  
  - It is a form of **compile-time polymorphism**.  
  - No `new` keyword is required.  

**Example:**
```csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }
}
```
Here, `Add` is overloaded with different parameter signatures.

---

### ⚖️ Key Takeaway  
- **Method Hiding** → Same method name in base and derived class, hides base implementation, decided at runtime based on reference type.  
- **Method Overloading** → Same method name in the same class, different parameter signatures, resolved at compile time.  

# 47 What is Garbage Collection?
- Garbage Collection (GC) is the process by which the .NET runtime automatically frees memory occupied by objects that are no longer in use.
- It prevents memory leaks by reclaiming unused memory and making it available for new allocations.

# 48 Difference Between `Dispose()` and `Finalize()`
- **Dispose():**
  - Part of `IDisposable` interface.
  - Called explicitly by developer (`obj.Dispose()`).
  - Used to free **unmanaged resources** (like file handles, DB connections).
- **Finalize():**
  - Called by GC before object destruction.
  - Used as a safety net to release unmanaged resources if `Dispose()` wasn’t called.
- Best practice: Implement `Dispose()` and suppress `Finalize()` using `GC.SuppressFinalize()`.


# 49 **What is the difference between `static`, `readonly`, and `const` in C#? Explain with examples and real-time usage.**

---

# Answer

`static`, `readonly`, and `const` are used for different purposes in C#.

| Keyword    | Purpose                        |
| ---------- | ------------------------------ |
| `static`   | Shared member for all objects  |
| `readonly` | Value assigned once at runtime |
| `const`    | Compile-time constant          |

---

# 1. static

`static` means:

```txt id="y7m2qp"
Member belongs to class, not object
```

Only one copy exists in memory.

---

# Example

```csharp id="m3jlwm"
public class Employee
{
    public static string CompanyName = "TCS";
}
```

Usage:

```csharp id="5jlwm"
Console.WriteLine(Employee.CompanyName);
```

No object creation needed.

---

# Memory Behavior

```txt id="9jlwm"
Single shared memory for all objects
```

---

# Real-Time Usage

Used for:

* Common configuration
* Utility methods
* Logging helpers
* Constants shared globally

Example:

```txt id="0jlwm"
Math.PI
Console.WriteLine()
```

---

# 2. readonly

`readonly` means:

```txt id="3jlwm"
Value can be assigned only once
```

Assignment allowed:

* At declaration
* Inside constructor

---

# Example

```csharp id="7jlwm"
public class Employee
{
    public readonly int EmployeeId;

    public Employee(int id)
    {
        EmployeeId = id;
    }
}
```

---

# Invalid

```csharp id="1jlwm"
EmployeeId = 200;
```

outside constructor → ❌ Error

---

# Real-Time Usage

Used when:

* Value comes at runtime
* Should not change later

Example:

```txt id="4jlwm"
Database connection settings
UserId
CreatedDate
```

---

# 3. const

`const` means:

```txt id="6jlwm"
Compile-time constant
```

Value:

* Must be assigned immediately
* Cannot change ever

---

# Example

```csharp id="8jlwm"
public class AppSettings
{
    public const double PI = 3.14;
}
```

---

# Important Rule

`const` is implicitly:

```txt id="2jlwm"
static
```

Access:

```csharp id="9xjlwm"
Console.WriteLine(AppSettings.PI);
```

---

# Invalid Example

```csharp id="4xjlwm"
public const DateTime CreatedDate = DateTime.Now;
```

❌ Error because:

```txt id="1xjlwm"
DateTime.Now is runtime value
```

---

# Difference Table

| Feature               | static             | readonly         | const        |
| --------------------- | ------------------ | ---------------- | ------------ |
| Belongs To            | Class              | Object           | Class        |
| Memory                | Single shared copy | Per object       | Compile-time |
| Can Change?           | Yes                | Only constructor | Never        |
| Runtime Assignment    | Yes                | Yes              | No           |
| Compile-Time Constant | No                 | No               | Yes          |
| Implicitly Static     | No                 | No               | Yes          |

---

# Combined Example

```csharp id="7xjlwm"
public class Employee
{
    // Shared for all objects
    public static string Company = "Infosys";

    // Runtime constant
    public readonly int EmployeeId;

    // Compile-time constant
    public const double Tax = 18.0;

    public Employee(int id)
    {
        EmployeeId = id;
    }
}
```

---

# Usage

```csharp id="0yjlwm"
Employee emp1 = new Employee(101);

Console.WriteLine(Employee.Company);

Console.WriteLine(emp1.EmployeeId);

Console.WriteLine(Employee.Tax);
```

---

# Output

```txt id="2yjlwm"
Infosys
101
18
```

---

# Real-Time Scenario

## static

```txt id="4yjlwm"
Application-wide shared cache
```

---

## readonly

```txt id="8yjlwm"
EmployeeId assigned from database
```

---

## const

```txt id="6yjlwm"
GST percentage
PI value
```

---

# Important Interview Points

## Can static variable change?

✅ Yes

```csharp id="1yjlwm"
Employee.Company = "Wipro";
```

---

## Can readonly variable change?

✅ Only inside constructor

---

## Can const variable change?

❌ Never

---

## Why const is faster?

Because compiler replaces value directly during compilation.

---

# 50 **What is the difference between `IEnumerable`, `IQueryable`, and `ICollection` in C#?**

---

# Difference Between IEnumerable, IQueryable, and ICollection

| Feature                  | IEnumerable                  | IQueryable                            | ICollection                                 |
| ------------------------ | ---------------------------- | ------------------------------------- | ------------------------------------------- |
| Namespace                | `System.Collections`         | `System.Linq`                         | `System.Collections.Generic`                |
| Purpose                  | Iterate collection in memory | Query data source efficiently         | Represents collection with add/remove/count |
| Execution                | In-memory execution          | Deferred execution on database/server | In-memory collection handling               |
| LINQ Support             | LINQ to Objects              | LINQ to SQL/Entities                  | Basic collection operations                 |
| Query Execution Location | Client side                  | Server side (DB)                      | Client side                                 |
| Best Use Case            | Small in-memory collections  | Database querying                     | Modifiable collections                      |
| Supports Add/Remove      | ❌ No                         | ❌ No                                  | ✅ Yes                                       |
| Performance with DB      | Poor for large data          | Better optimized                      | Not used for querying                       |

---

# 1. IEnumerable

`IEnumerable` is used to iterate collections one item at a time.

* Works with in-memory data
* Executes query on client side
* Good for looping collections

```csharp
IEnumerable<Employee> employees = db.Employees.ToList();

var result = employees.Where(x => x.Age > 25);
```

### What happens?

* Entire data loads into memory first
* Filtering happens after data retrieval

### SQL Generated

```sql
SELECT * FROM Employees
```

Then filtering happens in application memory.

---

# 2. IQueryable

`IQueryable` is used for querying remote data sources like databases.

* Executes query on database server
* Improves performance
* Supports deferred execution

```csharp
IQueryable<Employee> employees = db.Employees;

var result = employees.Where(x => x.Age > 25);
```

### What happens?

* Query translated into SQL
* Only filtered data fetched

### SQL Generated

```sql
SELECT * FROM Employees WHERE Age > 25
```

---

# 3. ICollection

`ICollection` is mainly used for collection manipulation.

* Supports `Add()`, `Remove()`, `Count`
* Used when collection modification is required

```csharp
ICollection<string> names = new List<string>();

names.Add("Aman");
names.Add("Rahul");

Console.WriteLine(names.Count);
```

---

# Real-Time Example

## Scenario: Employee Management System

### Use IEnumerable

When data is already loaded into memory.

```csharp
var employees = db.Employees.ToList();

IEnumerable<Employee> result =
    employees.Where(x => x.Department == "IT");
```

---

### Use IQueryable

When fetching filtered data from database.

```csharp
IQueryable<Employee> result =
    db.Employees.Where(x => x.Department == "IT");
```

---

### Use ICollection

When managing related entities.

```csharp
public class Department
{
    public ICollection<Employee> Employees { get; set; }
}
```

Used in Entity Framework navigation properties.

---

# Deferred Execution

`IQueryable` and `IEnumerable` both support deferred execution.

Query executes only when:

* `ToList()`
* `FirstOrDefault()`
* `Count()`
* `foreach`

is called.

---

# Key Interview Point

## Main Difference

* `IEnumerable` → Filters data in memory
* `IQueryable` → Filters data in database
* `ICollection` → Used to manage/modifying collections

---

# Which One Should You Use?

| Situation              | Recommended |
| ---------------------- | ----------- |
| Database filtering     | IQueryable  |
| Looping in-memory data | IEnumerable |
| Add/Remove items       | ICollection |

---

# 51 **Explain `async/await` in C# and how `SynchronizationContext` works.**

---

# What is async/await in C#?

`async` and `await` are used for asynchronous programming in C#.

They help execute long-running operations without blocking the main thread.

Examples:

* API calls
* Database operations
* File handling
* Network requests

---

# Why Use async/await?

Without async:

* Main thread gets blocked
* UI freezes
* Poor responsiveness

With async:

* Thread becomes free while waiting
* Better scalability and responsiveness

---

# Basic Example

```csharp id="j4f7vv"
public async Task GetDataAsync()
{
    Console.WriteLine("Start");

    await Task.Delay(3000);

    Console.WriteLine("End");
}
```

---

# How It Works

## Step-by-Step

```csharp id="k4izk9"
await Task.Delay(3000);
```

### Flow:

1. Method starts execution
2. `Task.Delay()` starts asynchronous operation
3. Current thread is released
4. Method pauses at `await`
5. After completion, execution resumes

---

# async Keyword

Marks method as asynchronous.

```csharp id="e7k7b6"
public async Task SaveDataAsync()
{
}
```

---

# await Keyword

Waits for async task completion without blocking thread.

```csharp id="r6m4o8"
await service.GetDataAsync();
```

---

# Return Types in Async Methods

| Return Type | Usage               |
| ----------- | ------------------- |
| `Task`      | No return value     |
| `Task<T>`   | Returns value       |
| `void`      | Event handlers only |

---

# Example with Return Value

```csharp id="84ryhb"
public async Task<int> GetNumberAsync()
{
    await Task.Delay(1000);

    return 10;
}
```

---

# Real-Time Example

## Calling API

```csharp id="f3iz0y"
public async Task<string> GetUsersAsync()
{
    HttpClient client = new HttpClient();

    return await client.GetStringAsync("https://api.com/users");
}
```

---

# What Happens Internally?

Compiler converts async method into:

* State machine
* Continuation callbacks

Simplified idea:

```csharp id="v9kqvq"
Task.Delay(3000).ContinueWith(x =>
{
    Console.WriteLine("Completed");
});
```

---

# What is SynchronizationContext?

`SynchronizationContext` decides:

## "On which thread should the continuation run after await?"

Very important in:

* UI applications
* ASP.NET
* WPF
* WinForms

---

# Example

```csharp id="x3zjlwm"
public async Task LoadData()
{
    Console.WriteLine(Thread.CurrentThread.ManagedThreadId);

    await Task.Delay(1000);

    Console.WriteLine(Thread.CurrentThread.ManagedThreadId);
}
```

---

# In UI Applications

After `await`,
execution resumes on original UI thread.

Because:

* UI controls can only be updated from UI thread
* `SynchronizationContext` captures original thread

---

# Flow with SynchronizationContext

## Before await

* Current context captured

## During await

* Thread released

## After task completion

* Continuation posted back to captured context

---

# Example in WPF/WinForms

```csharp id="6l5cg2"
private async void button_Click(object sender, EventArgs e)
{
    label1.Text = "Loading...";

    await Task.Delay(3000);

    label1.Text = "Completed";
}
```

UI remains responsive because continuation returns to UI thread.

---

# What is ConfigureAwait(false)?

Used to avoid capturing `SynchronizationContext`.

```csharp id="2tp9tm"
await Task.Delay(1000).ConfigureAwait(false);
```

---

# Why Use ConfigureAwait(false)?

Improves performance by avoiding thread marshaling.

Mostly used in:

* Libraries
* Backend services
* ASP.NET Core

---

# Difference

| With ConfigureAwait(false)          | Without ConfigureAwait(false) |
| ----------------------------------- | ----------------------------- |
| Does not return to original context | Returns to captured context   |
| Better performance                  | Safer for UI updates          |
| Used in libraries/services          | Used in UI apps               |

---

# Important ASP.NET Difference

## ASP.NET Framework

Uses `SynchronizationContext`.

## ASP.NET Core

Does NOT use `SynchronizationContext`.

That is why `ConfigureAwait(false)` has less impact in ASP.NET Core.

---

# Common Mistakes

## 1. Using .Result or .Wait()

```csharp id="3m1ghp"
var data = GetDataAsync().Result;
```

Can cause:

* Deadlocks
* Thread blocking

---

## 2. async void

Avoid except event handlers.

Bad:

```csharp id="3cz6a5"
public async void Save()
{
}
```

Good:

```csharp id="y4m8u4"
public async Task Save()
{
}
```

---

# Real-Time Scenario

## E-Commerce Website

### Without async

* Every request blocks thread
* Poor scalability

### With async

* Threads freed during DB/API calls
* More concurrent users handled

---

# Interview Key Points

## async/await

* Non-blocking asynchronous programming
* Improves responsiveness and scalability

## SynchronizationContext

* Controls continuation thread after await
* Important in UI apps

## ConfigureAwait(false)

* Avoids context capture
* Improves performance

---

# 52 **What are record types in C# and when would you use them over class?**

---

# What is a Record Type in C#?

A `record` is a reference type introduced in **C# 9** that is mainly used for:

* Immutable data
* Value-based equality
* Data transfer objects (DTOs)
* Read-only models

Records reduce boilerplate code.

---

# Basic Syntax

```csharp id="y7f0ps"
public record Employee(string Name, int Age);
```

Usage:

```csharp id="2s5km8"
var emp1 = new Employee("Aman", 28);
var emp2 = new Employee("Aman", 28);

Console.WriteLine(emp1 == emp2);
```

Output:

```txt id="l7ihys"
True
```

---

# Why Output is True?

Because records use:

## Value-based equality

They compare:

* Property values

Instead of:

* Memory references

---

# Class vs Record

## Class Example

```csharp id="2b2mzy"
public class Employee
{
    public string Name { get; set; }
    public int Age { get; set; }
}
```

```csharp id="djjymh"
var emp1 = new Employee { Name = "Aman", Age = 28 };
var emp2 = new Employee { Name = "Aman", Age = 28 };

Console.WriteLine(emp1 == emp2);
```

Output:

```txt id="ym3s4u"
False
```

Because class uses:

## Reference equality

---

# Record Features

| Feature                  | Record       | Class            |
| ------------------------ | ------------ | ---------------- |
| Equality Type            | Value-based  | Reference-based  |
| Immutable Support        | Excellent    | Manual           |
| Boilerplate Code         | Less         | More             |
| Best For                 | DTOs, Models | Business objects |
| Supports with expression | ✅            | ❌                |

---

# Immutability in Records

Records encourage immutable objects.

```csharp id="jlwm0m"
public record Employee(string Name, int Age);
```

Properties are init-only internally.

---

# with Expression

Creates modified copy of record.

```csharp id="e7vxg6"
var emp1 = new Employee("Aman", 28);

var emp2 = emp1 with { Age = 30 };
```

---

# Real-Time Example

## API Response DTO

```csharp id="xryvjo"
public record UserDto(
    int Id,
    string Name,
    string Email
);
```

Why record?

* Immutable
* Lightweight
* Easy comparison
* Cleaner code

---

# When to Use Record?

Use records when:

* Object represents data only
* Immutability is preferred
* Need value equality
* Working with DTOs
* Using CQRS/Event-driven systems

Examples:

* API models
* Request/response objects
* Configuration models
* Event messages

---

# When to Use Class?

Use classes when:

* Object has behavior/business logic
* Mutable state required
* Entity Framework entities
* Complex inheritance/business rules

Examples:

* Services
* Domain entities
* Managers
* Business objects

---

# Record Types

## Positional Record

```csharp id="f6e9lr"
public record Product(int Id, string Name);
```

---

## Standard Record

```csharp id="u3g3e8"
public record Product
{
    public int Id { get; init; }
    public string Name { get; init; }
}
```

---

# Record Struct

C# also supports record structs.

```csharp id="3k0ct0"
public readonly record struct Point(int X, int Y);
```

Value type + value equality.

---

# Equality Internally

Records automatically generate:

* Equals()
* GetHashCode()
* ToString()

---

# ToString Example

```csharp id="v5mvz0"
Console.WriteLine(emp1);
```

Output:

```txt id="5lcg91"
Employee { Name = Aman, Age = 28 }
```

---

# Real-Time Scenario

## Microservices Communication

```csharp id="n0r78p"
public record OrderCreatedEvent(
    int OrderId,
    decimal Amount
);
```

Why record?

* Immutable event
* Easy comparison
* Safer data sharing

---

# Important Interview Point

## Main Difference

### Class

* Reference equality
* Mutable by default
* Good for behavior-rich objects

### Record

* Value equality
* Immutable-friendly
* Good for data-centric objects

---

# Performance Consideration

Records are reference types by default.

They are not always faster than classes.

Choose based on:

* Design
* Immutability
* Equality requirements

Not only performance.

---

# 53 **What is the difference between `Func<T>`, `Action<T>`, and `Predicate<T>` in C#?**

---

# Overview

`Func`, `Action`, and `Predicate` are built-in generic delegates in C#.

They are commonly used in:

* LINQ
* Lambda expressions
* Callbacks
* Event handling
* Functional programming

---

# Quick Difference

| Delegate       | Returns Value  | Parameters | Purpose                              |
| -------------- | -------------- | ---------- | ------------------------------------ |
| `Func<T>`      | ✅ Yes          | 0 to 16    | Performs operation and returns value |
| `Action<T>`    | ❌ No           | 0 to 16    | Performs operation only              |
| `Predicate<T>` | ✅ Boolean only | 1          | Checks condition                     |

---

# 1. Func<T>

`Func` is used when:

* Method returns a value

The **last generic parameter** is always the return type.

---

## Syntax

```csharp id="9nrp0q"
Func<int, int, int> add;
```

Meaning:

* Takes two `int`
* Returns one `int`

---

## Example

```csharp id="prg6pi"
Func<int, int, int> add = (a, b) => a + b;

Console.WriteLine(add(10, 20));
```

Output:

```txt id="9l9q1m"
30
```

---

# Real-Time Example

## Calculate Discount

```csharp id="tyup9w"
Func<decimal, decimal> calculateGST =
    amount => amount * 0.18m;
```

---

# 2. Action<T>

`Action` is used when:

* Method does NOT return anything (`void`)

---

## Syntax

```csharp id="0mjlwm"
Action<string> print;
```

Meaning:

* Takes one string parameter
* Returns nothing

---

## Example

```csharp id="7b7mw9"
Action<string> print = name =>
{
    Console.WriteLine(name);
};

print("Aman");
```

---

# Real-Time Example

## Logging

```csharp id="0x7xtl"
Action<string> logger =
    message => Console.WriteLine(message);
```

---

# 3. Predicate<T>

`Predicate<T>` is used when:

* Method returns only `bool`
* Used for condition checking/filtering

---

## Syntax

```csharp id="jlwmkb"
Predicate<int> isEven;
```

Meaning:

* Takes one parameter
* Returns bool

---

## Example

```csharp id="7ijay0"
Predicate<int> isEven = number => number % 2 == 0;

Console.WriteLine(isEven(4));
```

Output:

```txt id="qrd1hl"
True
```

---

# Real-Time Example

## Employee Validation

```csharp id="0gqz6h"
Predicate<Employee> isAdult =
    emp => emp.Age >= 18;
```

---

# Visual Understanding

| Delegate  | Example                        |
| --------- | ------------------------------ |
| Func      | Input → Process → Return Value |
| Action    | Input → Process                |
| Predicate | Input → True/False             |

---

# Parameter Rules

---

## Func

```csharp id="i9h6q2"
Func<T1, T2, TResult>
```

Example:

```csharp id="0dkdd6"
Func<int, int, string>
```

* Two inputs
* One string return

---

## Action

```csharp id="3z9fbi"
Action<T1, T2>
```

No return value.

---

## Predicate

```csharp id="v25cv2"
Predicate<T>
```

Always:

* One input
* Bool return

---

# LINQ Usage Examples

---

## Func with Select

```csharp id="3ul0br"
var names = employees.Select(e => e.Name);
```

Internally uses:

```csharp id="0m8q0k"
Func<Employee, string>
```

---

## Predicate with Find

```csharp id="vb3qlm"
var result = list.Find(x => x > 10);
```

Internally uses:

```csharp id="smz2cw"
Predicate<int>
```

---

## Action with ForEach

```csharp id="jlwm4y"
list.ForEach(x => Console.WriteLine(x));
```

Internally uses:

```csharp id="z1vm29"
Action<int>
```

---

# Custom Delegate vs Built-In Delegates

Instead of:

```csharp id="9pd6yx"
delegate int AddDelegate(int a, int b);
```

Use:

```csharp id="7pjlwm"
Func<int, int, int>
```

Cleaner and reusable.

---

# When to Use Which?

| Scenario                  | Use       |
| ------------------------- | --------- |
| Need return value         | Func      |
| No return value           | Action    |
| Need true/false condition | Predicate |

---

# Important Interview Point

## Main Difference

### Func

Returns any type.

### Action

Returns nothing.

### Predicate

Returns only bool.

---

# Real-Time Scenario

## E-Commerce Application

### Func

Calculate tax:

```csharp id="2v49z7"
Func<decimal, decimal> taxCalculator
```

### Action

Send log:

```csharp id="6m0w4v"
Action<string> log
```

### Predicate

Validate stock:

```csharp id="1lb46k"
Predicate<Product> inStock
```


# 53 **What is `IDisposable` in C# and when should you implement it?**

---

# What is IDisposable?

`IDisposable` is an interface in C# used to release unmanaged resources manually.

Namespace:

```csharp id="vjlwmm"
System
```

It contains one method:

```csharp id="xyxydn"
void Dispose();
```

---

# Why is IDisposable Needed?

.NET has:

* Garbage Collector (GC)

GC automatically cleans:

* Managed memory

But GC does NOT immediately clean:

* File handles
* Database connections
* Network sockets
* Streams
* Unmanaged resources

So we use:

## IDisposable

to release resources properly.

---

# Common Resources That Need Disposal

| Resource             | Example           |
| -------------------- | ----------------- |
| File Streams         | FileStream        |
| Database Connections | SqlConnection     |
| Network Resources    | HttpClientHandler |
| Graphics Resources   | Bitmap            |
| Streams              | MemoryStream      |

---

# Basic Example

```csharp id="pkjz95"
public class MyResource : IDisposable
{
    public void Dispose()
    {
        Console.WriteLine("Resources Released");
    }
}
```

Usage:

```csharp id="otjlwm"
var resource = new MyResource();

resource.Dispose();
```

---

# Real-Time Example

## FileStream

```csharp id="u2ghpq"
FileStream fs = new FileStream(
    "test.txt",
    FileMode.Open
);

fs.Dispose();
```

If not disposed:

* File may remain locked
* Memory leak possible

---

# Best Practice → using Statement

```csharp id="jlwmqt"
using (FileStream fs = new FileStream("test.txt", FileMode.Open))
{
    // Work with file
}
```

What happens internally?

```csharp id="cj7zrz"
try
{
}
finally
{
    fs.Dispose();
}
```

---

# Modern Using Declaration (C# 8)

```csharp id="fjlwmm"
using FileStream fs =
    new FileStream("test.txt", FileMode.Open);
```

Cleaner syntax.

---

# Managed vs Unmanaged Resources

## Managed Resources

Handled by GC.

Examples:

* List
* String
* Objects

---

## Unmanaged Resources

NOT handled directly by GC.

Examples:

* File handles
* COM objects
* OS resources

These require `Dispose()`.

---

# IDisposable Pattern

Proper implementation:

```csharp id="sll3ae"
public class MyClass : IDisposable
{
    private bool disposed = false;

    public void Dispose()
    {
        Dispose(true);

        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (!disposed)
        {
            if (disposing)
            {
                // Dispose managed resources
            }

            // Free unmanaged resources

            disposed = true;
        }
    }

    ~MyClass()
    {
        Dispose(false);
    }
}
```

---

# What is GC.SuppressFinalize?

```csharp id="xrwjlwm"
GC.SuppressFinalize(this);
```

Tells GC:

* Finalizer already handled
* No need to call destructor

Improves performance.

---

# What is Finalizer?

```csharp id="a17lj0"
~MyClass()
{
}
```

Used as backup cleanup mechanism.

Runs when:

* GC collects object

But:

* Non-deterministic
* Slower than Dispose

---

# Dispose vs Finalize

| Dispose        | Finalize                |
| -------------- | ----------------------- |
| Manual cleanup | Automatic cleanup by GC |
| Fast           | Slower                  |
| Deterministic  | Non-deterministic       |
| Recommended    | Backup only             |

---

# When Should You Implement IDisposable?

Implement when your class:

* Uses unmanaged resources
* Holds disposable objects
* Uses streams/connections/files

---

# Example

```csharp id="zjlwmx"
public class ReportService : IDisposable
{
    private readonly SqlConnection _connection;

    public ReportService()
    {
        _connection = new SqlConnection("connection");
    }

    public void Dispose()
    {
        _connection.Dispose();
    }
}
```

---

# Real-Time Scenario

## Database Connection

```csharp id="2gkgg5"
using SqlConnection con =
    new SqlConnection(connectionString);

await con.OpenAsync();
```

Why?

* Releases DB connection back to pool
* Prevents connection leaks

---

# Important Interview Point

## Garbage Collector does NOT replace IDisposable

GC handles memory only.

`Dispose()` handles:

* External/unmanaged resources

---

# Common Mistakes

## 1. Forgetting Dispose()

Can cause:

* Memory leaks
* File locks
* Connection exhaustion

---

## 2. Using Object After Dispose

```csharp id="twjlwm"
fs.Dispose();

fs.ReadByte();
```

Causes exception.

---

## 3. Not Disposing HttpClientHandler/Streams

Can create:

* Socket exhaustion
* Resource leaks

---

# IDisposable in ASP.NET Core

Commonly used with:

* DbContext
* Streams
* Service scopes

Example:

```csharp id="jlwm4f"
using var scope =
    serviceProvider.CreateScope();
```

---

# IAsyncDisposable

For asynchronous cleanup.

```csharp id="xwjlwm"
public class MyService : IAsyncDisposable
{
    public async ValueTask DisposeAsync()
    {
        await Task.CompletedTask;
    }
}
```

Used with:

```csharp id="vjlwm7"
await using var service = new MyService();
```

---

# Difference Between IDisposable and IAsyncDisposable

| IDisposable         | IAsyncDisposable     |
| ------------------- | -------------------- |
| Synchronous cleanup | Asynchronous cleanup |
| Dispose()           | DisposeAsync()       |
| using               | await using          |

---

