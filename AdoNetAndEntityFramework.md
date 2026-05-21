
# 1. **Can we use ADO.NET and Entity Framework together in the same project?**
 Yes, but it should be done carefully. EF is built on top of ADO.NET, so mixing them can cause **transaction, connection, and change tracking issues** if not managed properly.

---

# 2. **What problems occur when mixing ADO.NET and EF?**
* Transaction conflicts
* Multiple connections
* EF not tracking changes made via ADO.NET
* Data inconsistency
* Increased code complexity

---

# 3. **When would you prefer ADO.NET over Entity Framework in a project?**
* For **bulk operations** (large inserts/updates).
* When you need **fine-grained performance tuning**.
* For calling **complex stored procedures**.

---

# 4. **How can you make sure EF and ADO.NET use the same transaction?**

 Use `context.Database.BeginTransaction()` and then share the connection and transaction object with ADO.NET code.

Example:

```csharp
using (var transaction = context.Database.BeginTransaction())
{
    // EF operation
    context.Users.Add(new User { Name = "Aman" });
    context.SaveChanges();

    // ADO.NET operation with same connection
    using (var command = context.Database.GetDbConnection().CreateCommand())
    {
        command.Transaction = transaction.GetDbTransaction();
        command.CommandText = "INSERT INTO Logs VALUES ('User Added')";
        command.ExecuteNonQuery();
    }

    transaction.Commit();
}
```

---

# 5. **Which is better: ADO.NET or Entity Framework?**



* **ADO.NET** → Best for **performance-critical, low-level control**.
* **EF** → Best for **developer productivity and maintainability**.
* Use EF for most scenarios, ADO.NET only when needed.
Got it 👍 you want the **interview-style question + answer** format.
Here’s how it can be framed:

---
# 6 **How does automatic connection closing work in ADO.NET connection-oriented architecture?**
In ADO.NET connection-oriented architecture, connections to the database are managed explicitly using classes like `SqlConnection`. However, there are ways where connections can be automatically closed:

1. **Using `using` Statement**
   Wrapping a `SqlConnection` in a `using` block ensures the connection is automatically closed and disposed when the block ends—even if an exception occurs.

   ```csharp
   using (SqlConnection con = new SqlConnection("connection_string"))
   {
       con.Open();
       SqlCommand cmd = new SqlCommand("SELECT * FROM Employees", con);
       SqlDataReader reader = cmd.ExecuteReader();
   } // con.Close() automatically called here
   ```

2. **Connection Pooling**
   When `Close()` or `Dispose()` is called, the connection is not physically closed but returned to the pool. If a developer forgets to close it, the garbage collector eventually releases it, but this is not reliable.

3. **DataAdapter with Fill()**
   When using `SqlDataAdapter` with `Fill()`, the connection is opened and closed automatically inside the method.

   ```csharp
   SqlDataAdapter da = new SqlDataAdapter("SELECT * FROM Employees", "connection_string");
   DataTable dt = new DataTable();
   da.Fill(dt); // opens & closes automatically
   ```

4. **SqlDataReader with CommandBehavior.CloseConnection**
   If a `SqlDataReader` is created with `CommandBehavior.CloseConnection`, the associated connection is automatically closed when the reader is closed.

   ```csharp
   SqlCommand cmd = new SqlCommand("SELECT * FROM Employees", con);
   SqlDataReader reader = cmd.ExecuteReader(CommandBehavior.CloseConnection);
   while (reader.Read())
   {
       Console.WriteLine(reader["Name"]);
   }
   reader.Close(); // automatically closes connection too
   ```
Got it 👍 Let me format it properly with the **question and answer**.

---

# 7 : What is Lazy Loading in Entity Framework?

**Answer:**
Lazy Loading in Entity Framework is a technique where related data (navigation properties) is **loaded from the database only when it is first accessed**, not when the parent entity is initially retrieved.

---

### **Example**

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }

    // Virtual enables lazy loading
    public virtual ICollection<Course> Courses { get; set; }
}

public class Course
{
    public int Id { get; set; }
    public string Title { get; set; }
}
```

```csharp
var student = context.Students.FirstOrDefault(); 
// Only student is loaded here

var courses = student.Courses; 
// At this point, EF fires another query to load Courses
```

---

### **Key Points**

* Works when navigation properties are marked as **virtual** (EF creates proxies).
* Delays fetching until needed → improves initial performance.
* Can cause **N+1 query problem** if looping over many entities.

---

### **Comparison of Loading Types**

| Loading Type         | When Data Loads           | How to Use                      | Pros               | Cons                         |
| -------------------- | ------------------------- | ------------------------------- | ------------------ | ---------------------------- |
| **Lazy Loading**     | When property is accessed | `virtual` navigation properties | Saves initial cost | Multiple queries (N+1 issue) |
| **Eager Loading**    | With main query           | `.Include()`                    | Fewer DB trips     | Loads unused data            |
| **Explicit Loading** | On demand, manually       | `context.Entry(...).Load()`     | Full control       | More code                    |

---

✅ **In short:**
Lazy Loading = Data is retrieved **only when accessed**, not immediately.

---
# 8 **How do you create a many-to-many relationship in Entity Framework Core (EF Core)?**

### ✅ Answer  

In EF Core, a many-to-many relationship is created by defining navigation properties on both entities. EF Core automatically generates a join table, or you can explicitly configure one if you need more control.

---

#### 🔹 Example 1: Implicit Join Table  
```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }

    public List<Course> Courses { get; set; } = new();
}

public class Course
{
    public int Id { get; set; }
    public string Title { get; set; }

    public List<Student> Students { get; set; } = new();
}
```

- EF Core will create a join table (e.g., `StudentCourse`) automatically.  
- No need to define the join entity unless you want extra columns.

---

#### 🔹 Example 2: Fluent API Customization  
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Student>()
        .HasMany(s => s.Courses)
        .WithMany(c => c.Students)
        .UsingEntity(j => j.ToTable("Enrollments"));
}
```

- This renames the join table to **Enrollments**.  
- EF Core still manages the relationship automatically.

---

#### 🔹 Example 3: Explicit Join Entity (with extra fields)  
```csharp
public class Enrollment
{
    public int StudentId { get; set; }
    public Student Student { get; set; }

    public int CourseId { get; set; }
    public Course Course { get; set; }

    public DateTime EnrollmentDate { get; set; }
}
```

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Enrollment>()
        .HasKey(e => new { e.StudentId, e.CourseId });

    modelBuilder.Entity<Enrollment>()
        .HasOne(e => e.Student)
        .WithMany(s => s.Enrollments)
        .HasForeignKey(e => e.StudentId);

    modelBuilder.Entity<Enrollment>()
        .HasOne(e => e.Course)
        .WithMany(c => c.Enrollments)
        .HasForeignKey(e => e.CourseId);
}
```

---

### 📌 Key Takeaways
- Use **implicit join tables** when you don’t need extra columns.  
- Use **explicit join entities** when you need metadata (like `EnrollmentDate`).  
- EF Core automatically handles composite keys and cascade deletes.  

---
#  9 At the start of the program, the `users` collection has **112 rows** with `Id > 100`.  
What will be the output of the following code?

```csharp
var data = (from k in users
            where k.Id > 100
            select k);

var coll = (from k in users
            where k.Id > 100
            select k).ToList(); // 112 records

users = users.Add(new User(){Id = 158});

int dataCount = data.Count();
int colCount = coll.Count();

print(dataCount);
print(colCount);
```

---

### ✅ Answer:

1. **`data`**  
   - This is a **deferred LINQ query** (`IEnumerable`).  
   - It is not executed until you call `.Count()`.  
   - When `data.Count()` runs, it re-executes the query on the updated `users` collection.  
   - Since a new user with `Id = 158` was added, the count becomes **113**.

2. **`coll`**  
   - This is a **materialized list** created by `.ToList()`.  
   - It was executed immediately at the time of definition (before adding the new user).  
   - So it contains only the original 112 records.  
   - `coll.Count()` remains **112**.

---

### 📌 Final Output:
```
113
112
```

---

👉 **Key takeaway:**  
- `IEnumerable` queries (`data`) are **deferred** and reflect changes in the source collection.  
- `.ToList()` (`coll`) is **immediate execution** and does not reflect later changes.  

---

# 10 **What if the database column name and entity property name are different in Entity Framework Core Database First? How do you map them?**

# Answer

If:

* Database column name is different
* Entity property name is different

then we use:

```txt id="n7ghj5"
HasColumnName()
```

inside:

```txt id="43kzve"
OnModelCreating()
```

to map them manually.

---

# Example

## Database Table

```sql id="mj0a3f"
CREATE TABLE Employee
(
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    emp_email VARCHAR(100)
)
```

---

# Entity Class

```csharp id="jlwm2q"
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }
}
```

Here:

| Database Column | Entity Property |
| --------------- | --------------- |
| emp_id          | Id              |
| emp_name        | Name            |
| emp_email       | Email           |

Names are different.

---

# Mapping in DbContext

```csharp id="5jlwm"
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Employee>(entity =>
    {
        entity.ToTable("Employee");

        entity.Property(e => e.Id)
              .HasColumnName("emp_id");

        entity.Property(e => e.Name)
              .HasColumnName("emp_name");

        entity.Property(e => e.Email)
              .HasColumnName("emp_email");
    });
}
```

---

# How It Works

Entity Framework understands:

```txt id="7jlwm"
Id      -> emp_id
Name    -> emp_name
Email   -> emp_email
```

Even though names are different.

---

# Using Data Annotation Alternative

You can also use:

```txt id="jlwm1x"
[Column]
```

attribute.

---

# Example

```csharp id="mjlwm1"
using System.ComponentModel.DataAnnotations.Schema;

public class Employee
{
    [Column("emp_id")]
    public int Id { get; set; }

    [Column("emp_name")]
    public string Name { get; set; }

    [Column("emp_email")]
    public string Email { get; set; }
}
```

---

# Which Approach is Better?

| Approach                     | Recommended               |
| ---------------------------- | ------------------------- |
| Fluent API (`HasColumnName`) | ✅ Best for Database First |
| Data Annotation (`[Column]`) | Small projects            |

---

# Real-Time Example

Database:

```txt id="jlwm2m"
tbl_employee
emp_nm
emp_mail
```

Application Model:

```txt id="6jlwm"
Employee
Name
Email
```

Mapping helps maintain:

* Clean coding standards
* Readable entity names
* Legacy database compatibility

---

# Important Interview Points

## Why use different property names?

Because:

* Old database naming conventions may exist
* Application follows clean C# naming standards

Example:

```txt id="xjlwm"
DB Column: emp_nm
C# Property: EmployeeName
```
---

# 11 **How do you implement pagination in LINQ / Entity Framework Core? Explain with example.**

---

# Answer

Pagination is used to:

* Fetch limited records
* Improve performance
* Reduce API response size
* Handle large datasets efficiently

In LINQ, pagination is implemented using:

```txt id="f0x9sm"
Skip()
Take()
```

---

# Formula

```txt id="0y3g4l"
Skip((PageNumber - 1) * PageSize)
Take(PageSize)
```

---

# Example Scenario

Suppose:

* Total Employees = 1000
* Page Size = 10

### Page 1

```txt id="jlwm9d"
Skip(0).Take(10)
```

### Page 2

```txt id="jlwm8t"
Skip(10).Take(10)
```

### Page 3

```txt id="jlwm7n"
Skip(20).Take(10)
```

---

# Entity Example

```csharp id="jlwm3n"
public class Employee
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }
}
```

---

# Pagination Using LINQ

```csharp id="5gjlwm"
int pageNumber = 2;
int pageSize = 5;

var employees = await _context.Employees
    .OrderBy(x => x.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync();
```

---

# Generated SQL Query

Entity Framework converts it into:

```sql id="jlwm6r"
SELECT *
FROM Employee
ORDER BY Id
OFFSET 5 ROWS
FETCH NEXT 5 ROWS ONLY
```

---

# API Example

```csharp id="jlwm2v"
[HttpGet]
public async Task<IActionResult> GetEmployees(
    int pageNumber = 1,
    int pageSize = 10)
{
    var employees = await _context.Employees
        .OrderBy(x => x.Id)
        .Skip((pageNumber - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();

    return Ok(employees);
}
```

---

# URL Example

```txt id="jlwm1q"
api/employee?pageNumber=2&pageSize=10
```

---

# Pagination Response Model

```csharp id="jlwm0v"
public class PagedResponse<T>
{
    public int PageNumber { get; set; }

    public int PageSize { get; set; }

    public int TotalRecords { get; set; }

    public List<T> Data { get; set; }
}
```

---

# Complete Example with Total Count

```csharp id="8jlwm"
[HttpGet]
public async Task<IActionResult> GetEmployees(
    int pageNumber = 1,
    int pageSize = 10)
{
    var totalRecords = await _context.Employees.CountAsync();

    var employees = await _context.Employees
        .OrderBy(x => x.Id)
        .Skip((pageNumber - 1) * pageSize)
        .Take(pageSize)
        .ToListAsync();

    var response = new PagedResponse<Employee>
    {
        PageNumber = pageNumber,
        PageSize = pageSize,
        TotalRecords = totalRecords,
        Data = employees
    };

    return Ok(response);
}
```

---

# Sample Response

```json id="jlwm5k"
{
  "pageNumber": 1,
  "pageSize": 10,
  "totalRecords": 100,
  "data": [
    {
      "id": 1,
      "name": "Aman"
    }
  ]
}
```

---

# Why OrderBy is Important?

Without:

```csharp id="jlwm4h"
OrderBy()
```

pagination may return inconsistent results.

Correct:

```csharp id="jlwm3h"
.OrderBy(x => x.Id)
.Skip()
.Take()
```

---

# Real-Time Usage

Used in:

* Employee listing
* Product catalog
* Order history
* Banking transactions
* Admin dashboards

Example:

```txt id="jlwm2s"
Amazon product listing
LinkedIn connections
Gmail inbox
```

---

# Performance Optimization

Best Practices:

* Always use `OrderBy`
* Use indexing on sorting column
* Avoid loading all records
* Use projection (`Select`)
* Use async queries

---

# Advanced Pagination (Projection)

```csharp id="jlwm1l"
var employees = await _context.Employees
    .OrderBy(x => x.Id)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .Select(x => new EmployeeDto
    {
        Id = x.Id,
        Name = x.Name
    })
    .ToListAsync();
```

---

# Important Interview Points

## Difference Between Skip and Take

| Method | Purpose        |
| ------ | -------------- |
| Skip() | Ignore records |
| Take() | Fetch records  |

---



