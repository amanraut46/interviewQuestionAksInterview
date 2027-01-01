# **Aman’s 15-Day Senior .NET Full Stack Interview Preparation Bootcamp**

Preparation plan

# **5–19 January 2027**

**Target:** Senior .NET Full Stack Developer

**Daily commitment:** 5–6 hours

**Primary stack:** C# · .NET 8/10 · Web API · React · TypeScript · SQL Server · Azure · Azure DevOps

**Outcome:** Be prepared for technical interviews, coding rounds, architecture discussions and project-based scenario questions.

One important approach: we'll prepare at senior level, not just revise definitions. For each concept, you should be able to:

1. Explain what it is.
2. Explain why it is needed.
3. Write working code.
4. Explain a real-world use case.
5. Discuss alternatives, limitations and performance.

## **1. Daily study routine**

Follow this routine for all 15 days.

| Time        | Activity                  | Duration |
| ----------- | ------------------------- | -------- |
| 9:00–10:30  | Detailed concept learning | 1.5 hr   |
| 10:30–11:30 | Coding / hands-on         | 1 hr     |
| 11:30–12:30 | Interview questions       | 1 hr     |
| 2:00–3:00   | Practical assignment      | 1 hr     |
| 3:00–3:30   | Mock interview / revision | 30 min   |

Total: 5 hours. Use the sixth hour for difficult concepts, extra coding and revision.

## **2. Your 15-day curriculum**

## **Week 1 – Backend engineering**

5–11 January

1. **Day 1 – C# and OOP**

   OOP, SOLID, interfaces, abstract classes, collections, generics and memory fundamentals.
2. **Day 2 – Advanced C# and LINQ**

   Delegates, events, LINQ, IEnumerable, IQueryable, async/await, Task, threading and GC.
3. **Day 3 – ASP.NET Core Web API**

   Request pipeline, middleware, DI, filters, controllers, REST API, exception handling and logging.
4. **Day 4 – Security and authentication**

   JWT, claims, roles, policies, CORS, refresh tokens, API versioning and rate limiting.
5. **Day 5 – EF Core and Dapper**

   DbContext, migrations, relationships, tracking, LINQ, transactions, Dapper and repository patterns.
6. **Day 6 – SQL Server**

   Joins, CTE, window functions, stored procedures, indexing, execution plans and query optimization.
7. **Day 7 – Backend revision and mock**

   Complete API exercise, SQL coding and a 60-minute backend interview simulation.

## **Week 2 – Frontend, Azure and architecture**

12–19 January

1. **Day 8 – JavaScript and TypeScript**

   ES6+, closures, promises, event loop, TypeScript types, interfaces and generics.
2. **Day 9 – React fundamentals**

   JSX, components, props, state, hooks, forms, routing and API integration.
3. **Day 10 – Advanced React and Redux**

   Custom hooks, Context, Redux Toolkit, async thunks, RTK Query and performance.
4. **Day 11 – Azure core services**

   App Service, Functions, Service Bus, Blob Storage, Key Vault and Managed Identity.
5. **Day 12 – Advanced Azure**

   Data Factory, Cosmos DB, App Insights, Monitor, Log Analytics, KQL and troubleshooting.
6. **Day 13 – Azure DevOps and containers**

   CI/CD, YAML, agents, PR policies, Docker, Docker Compose and Kubernetes fundamentals.
7. **Day 14 – Architecture and testing**

   Clean Architecture, CQRS, microservices, design patterns, HLD, LLD, xUnit and Moq.
8. **Day 15 – Final interview simulation**

   Full-stack coding round, SQL round, Azure round, project explanation and senior-level mock interview.

# **3. Detailed day-wise learning material**

## **Day 1 – 5 January: C# fundamentals and OOP**

**Learning objective:** Explain C# fundamentals with practical examples and understand why SOLID principles matter in enterprise applications.

### **Topics and notes**

**1. Four pillars of OOP**

| Principle     | Meaning                   | Example                   |
| ------------- | ------------------------- | ------------------------- |
| Encapsulation | Protect internal state    | Private salary field      |
| Abstraction   | Hide implementation       | IPaymentService           |
| Inheritance   | Reuse functionality       | Manager inherits Employee |
| Polymorphism  | Different implementations | Different payment methods |

**2. Interface vs abstract class**

- Interface defines a contract.
- Abstract class can contain shared implementation and state.
- A class can implement multiple interfaces.
- A class can inherit only one class.
- Use interfaces for loose coupling and abstractions.

**3. SOLID principles**

- S: Single Responsibility – one reason to change.
- O: Open/Closed – extend without modifying stable code.
- L: Liskov Substitution – derived types should be substitutable.
- I: Interface Segregation – smaller focused interfaces.
- D: Dependency Inversion – depend on abstractions.

### **Practical C# code**

```csharp
public interface IPaymentService
{
    Task<bool> ProcessPaymentAsync(
        decimal amount,
        CancellationToken cancellationToken);
}

public class CardPaymentService : IPaymentService
{
    public async Task<bool> ProcessPaymentAsync(
        decimal amount,
        CancellationToken cancellationToken)
    {
        await Task.Delay(100, cancellationToken);

        Console.WriteLine($"Paid: {amount}");

        return true;
    }
}

public class OrderService
{
    private readonly IPaymentService _paymentService;

    public OrderService(IPaymentService paymentService)
    {
        _paymentService = paymentService;
    }

    public async Task PlaceOrderAsync(
        decimal amount,
        CancellationToken cancellationToken)
    {
        bool success = await _paymentService
            .ProcessPaymentAsync(amount, cancellationToken);

        if (!success)
            throw new InvalidOperationException("Payment failed");
    }
}
```

**Understand:** This demonstrates abstraction, dependency inversion, constructor injection and separation of responsibilities.

### **Interview questions**

1. What are the four pillars of OOP?
2. Explain SOLID with real examples.
3. Abstract class vs interface?
4. Can an interface have implemented methods?
5. What is dependency inversion?
6. What is encapsulation?
7. What is polymorphism?
8. Value type vs reference type?
9. What is boxing and unboxing?
10. String vs StringBuilder?

### **Assignment**

Create an Employee Management class library.

- Employee base class.
- Developer and Manager derived classes.
- Salary calculation through polymorphism.
- Interfaces for employee repository.
- Apply all five SOLID principles.

### **Daily mock interview**

Explain how you would design a payment system supporting UPI, card and net banking without tightly coupling the application to payment providers.

## **Day 2 – 6 January: Advanced C# and LINQ**

**Learning objective:** Write efficient C# code and explain asynchronous execution and collection behavior.

### **Topics**

1. Delegates and multicast delegates.
2. Events.
3. Func, Action and Predicate.
4. Lambda expressions.
5. Extension methods.
6. Generics and constraints.
7. IEnumerable vs IQueryable.
8. Deferred vs immediate execution.
9. LINQ operators.
10. Async/await and Task.
11. Task.WhenAll vs Task.WhenAny.
12. Thread vs Task.
13. Garbage collection and IDisposable.

### **Important code examples**

**LINQ**

```csharp
var employees = new List<Employee>
{
    new() { Id = 1, Name = "A", Salary = 80000 },
    new() { Id = 2, Name = "B", Salary = 60000 },
    new() { Id = 3, Name = "C", Salary = 90000 }
};

var result = employees
    .Where(e => e.Salary > 65000)
    .OrderByDescending(e => e.Salary)
    .Select(e => new
    {
        e.Name,
        e.Salary
    })
    .ToList();
```

**Async programming**

```csharp
public async Task LoadDataAsync()
{
    Task<string> task1 = GetEmployeeAsync();
    Task<string> task2 = GetDepartmentAsync();

    await Task.WhenAll(task1, task2);

    Console.WriteLine(task1.Result);
    Console.WriteLine(task2.Result);
}
```

In production, use `await` on each task after `WhenAll` rather than blocking with `.Result`.

### **Interview questions**

1. IEnumerable vs IQueryable?
2. What is deferred execution?
3. What is a delegate?
4. Func vs Action vs Predicate?
5. What are extension methods?
6. What is a generic constraint?
7. Task vs Thread?
8. Explain async and await.
9. When would you use Task.WhenAll?
10. What is garbage collection?
11. What is IDisposable?
12. How do you avoid blocking calls in ASP.NET Core?

### **Assignment**

Write 15 LINQ programs:

- Second-highest salary.
- Group employees by department.
- Find duplicates.
- Join employees and departments.
- Find employees earning above department average.
- Convert list to dictionary.
- Find top three employees.
- Implement pagination.

### **Daily mock**

Your API calls three external services. How would you execute these requests concurrently, handle partial failures and implement cancellation?

## **Day 3 – 7 January: ASP.NET Core Web API**

**Learning objective:** Understand the complete lifecycle of an HTTP request.

### **Topics**

- ASP.NET Core hosting.
- Kestrel.
- Middleware pipeline.
- Dependency injection.
- Service lifetimes.
- Controllers and Minimal APIs.
- Model binding and validation.
- Filters.
- Global exception handling.
- Logging.
- Configuration.
- REST principles.
- Swagger/OpenAPI.

### **Request pipeline**

HTTP RequestKestrelException MiddlewareAuthenticationAuthorizationRouting and EndpointControllerBusiness ServiceRepository / EF CoreSQL ServerHTTP Response

### **Middleware code**

```csharp
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestLoggingMiddleware> _logger;

    public RequestLoggingMiddleware(
        RequestDelegate next,
        ILogger<RequestLoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        _logger.LogInformation(
            "Request: {Method} {Path}",
            context.Request.Method,
            context.Request.Path);

        await _next(context);
    }
}
```

Register in the application pipeline:

```csharp
app.UseMiddleware<RequestLoggingMiddleware>();
```

### **Dependency injection lifetimes**

| Lifetime  | Behavior                              | Typical use                 |
| --------- | ------------------------------------- | --------------------------- |
| Transient | New instance each resolution          | Lightweight services        |
| Scoped    | One instance per request scope        | DbContext                   |
| Singleton | One instance for application lifetime | Thread-safe shared services |

**Senior-level warning:** Never directly inject a scoped DbContext into a singleton. Use an appropriate scope or factory when necessary.

### **Interview questions**

1. Explain ASP.NET Core request lifecycle.
2. Middleware vs filters?
3. Scoped vs Singleton vs Transient?
4. What is Kestrel?
5. How does routing work?
6. How does model binding work?
7. How do you implement global exception handling?
8. How do you configure logging?
9. Controller vs Minimal API?
10. What is API versioning?
11. How do you implement pagination?
12. How do you improve API performance?

### **Assignment**

Build Employee Web API with:

- GET all employees.
- GET by ID.
- POST employee.
- PUT employee.
- DELETE employee.
- DTOs and validation.
- Service and repository layers.
- Dependency injection.
- Global exception handling.

### **Daily mock**

Your API response time increases from 200 ms to 5 seconds in production. Explain how you investigate it.

## **Day 4 – 8 January: Security and authentication**

### **Topics**

- Authentication vs authorization.
- JWT structure.
- Token generation.
- Token validation.
- Claims and roles.
- Role-based and policy-based authorization.
- Refresh token rotation and revocation.
- CORS.
- Rate limiting.
- API security.
- Secret management.
- HTTPS.

### **JWT flow**

User LoginValidate CredentialsGenerate Access TokenReact stores token securelyAPI Request with Bearer TokenJWT MiddlewareValidate Signature and ExpiryAuthorization PolicyProtected API

### **Authorization example**

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    options.AddPolicy("CanManageEmployees", policy =>
        policy.RequireClaim("permission", "employee.manage"));
});
```

```csharp
[Authorize(Policy = "AdminOnly")]
[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    return NoContent();
}
```

### **Interview questions**

1. Authentication vs authorization?
2. Explain JWT structure.
3. What are JWT claims?
4. How do refresh tokens work?
5. How do you revoke a refresh token?
6. Role-based vs policy-based authorization?
7. What is CORS?
8. How do you protect APIs?
9. How do you store secrets?
10. What is rate limiting?
11. What is OAuth 2.0?
12. What is OpenID Connect?

### **Assignment**

Add JWT to the Employee API, implement Admin and Employee roles, and create refresh token rotation with server-side storage and revocation.

### **Daily mock**

A user with the Employee role is able to delete an employee record. How do you investigate and fix this security issue?

## **Day 5 – 9 January: EF Core and Dapper**

### **Topics**

- DbContext and DbSet.
- Code First and Database First.
- Migrations.
- Entity relationships.
- Tracking and NoTracking.
- Eager, lazy and explicit loading.
- LINQ translation.
- Transactions.
- Optimistic concurrency.
- Dapper.
- Repository pattern.
- N+1 query problem.

### **EF Core example**

```csharp
public class EmployeeRepository
{
    private readonly AppDbContext _context;

    public EmployeeRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<List<Employee>> GetEmployeesAsync(
        CancellationToken cancellationToken)
    {
        return await _context.Employees
            .AsNoTracking()
            .Where(e => e.IsActive)
            .OrderBy(e => e.Name)
            .ToListAsync(cancellationToken);
    }
}
```

### **Dapper example**

```csharp
const string sql = """
    SELECT Id, Name, Salary
    FROM Employees
    WHERE IsActive = @IsActive
    """;

var employees = await connection.QueryAsync<Employee>(
    sql,
    new { IsActive = true });
```

### **Interview questions**

1. EF Core vs Dapper?
2. What is DbContext?
3. Why use AsNoTracking?
4. What is change tracking?
5. Eager vs lazy loading?
6. Explain N+1 query problem.
7. What are migrations?
8. How do transactions work?
9. How do you handle concurrency?
10. How do you optimize EF Core queries?
11. What is repository pattern?
12. How do you call stored procedures using Dapper?

### **Assignment**

Create a complete Employee API using EF Core and Dapper. Include one stored procedure with input and output parameters.

### **Daily mock**

Your EF Core API is slow because it loads thousands of unnecessary related records. How would you optimize it?

## **Day 6 – 10 January: SQL Server**

### **Topics**

1. Joins and subqueries.
2. CTE and recursive CTE.
3. Window functions.
4. Stored procedures.
5. Views and functions.
6. Temp tables vs table variables.
7. Clustered and non-clustered indexes.
8. Execution plans.
9. Query optimization.
10. ACID.
11. Isolation levels.
12. Deadlocks.

### **Practical SQL**

**Second-highest salary**

```sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employees
WHERE Salary < (
    SELECT MAX(Salary)
    FROM Employees
);
```

**Top three salaries by department**

```sql
WITH RankedEmployees AS
(
    SELECT
        Id,
        Name,
        DepartmentId,
        Salary,
        DENSE_RANK() OVER
        (
            PARTITION BY DepartmentId
            ORDER BY Salary DESC
        ) AS SalaryRank
    FROM Employees
)
SELECT *
FROM RankedEmployees
WHERE SalaryRank <= 3;
```

**Find duplicate email addresses**

```sql
SELECT Email, COUNT(*) AS Total
FROM Employees
GROUP BY Email
HAVING COUNT(*) > 1;
```

### **Interview questions**

1. Clustered vs non-clustered index?
2. What is an execution plan?
3. What is a deadlock?
4. How do you identify a deadlock?
5. CTE vs temp table?
6. What are window functions?
7. RANK vs DENSE_RANK?
8. What is normalization?
9. What is denormalization?
10. What are isolation levels?
11. What is parameter sniffing?
12. How do you optimize a slow stored procedure?

### **Assignment**

Solve 20 SQL questions on HackerRank or LeetCode. Build indexes for an Employee table and compare query plans before and after indexing.

### **Daily mock**

A stored procedure takes 10 seconds in production but 200 ms in development. Explain your troubleshooting approach.

## **Day 7 – 11 January: Backend mock and revision**

**Revision checklist**

- C# and OOP.
- SOLID.
- Async programming.
- LINQ.
- Web API pipeline.
- Middleware and DI.
- JWT.
- EF Core and Dapper.
- SQL joins and indexes.

**Hands-on assignment:** Complete an Employee Management API with JWT, EF Core, Dapper, stored procedures, pagination and logging.

**Mock interview:** 60 minutes, divided into:

- 15 minutes C#.
- 15 minutes Web API.
- 15 minutes SQL.
- 15 minutes project and scenario discussion.

# **Week 2 – Frontend, Azure and architecture**

## **Day 8 – 12 January: JavaScript and TypeScript**

**Learning objective:** Understand JavaScript execution and write type-safe frontend code.

### **Topics and notes**

| Topic                 | What to understand                 |
| --------------------- | ---------------------------------- |
| var, let, const       | Scope and reassignment             |
| Hoisting              | Declaration behavior               |
| Closure               | Function remembers lexical scope   |
| Promise               | Asynchronous result                |
| Event loop            | Microtasks and macrotasks          |
| Map / Filter / Reduce | Array transformation               |
| Spread / Rest         | Working with objects and arguments |
| Type vs Interface     | TypeScript contracts               |
| Generics              | Reusable type-safe code            |
| Union types           | Multiple possible types            |

### **Code examples**

**Closure**

```javascript
function createCounter() {
    let count = 0;

    return function () {
        count++;
        return count;
    };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
```

**TypeScript generics**

```typescript
interface ApiResponse<T> {
    data: T;
    success: boolean;
    message: string;
}

interface Employee {
    id: number;
    name: string;
}

const response: ApiResponse<Employee[]> = {
    data: [
        { id: 1, name: "Aman" }
    ],
    success: true,
    message: "Success"
};
```

### **Interview questions**

1. What is closure?
2. Explain JavaScript event loop.
3. Promise vs async/await?
4. What is hoisting?
5. \== vs ===?
6. Map vs forEach?
7. Shallow copy vs deep copy?
8. Type vs interface?
9. What are TypeScript generics?
10. What are utility types?

### **Assignment**

- Solve 15 JavaScript problems.
- Write five TypeScript interfaces.
- Build a typed Employee API service.
- Implement promise chaining and async/await.

### **Daily mock**

Explain what happens when a React application calls an API, receives a Promise and updates the UI.

## **Day 9 – 13 January: React fundamentals**

**Learning objective:** Understand React rendering, component communication and lifecycle.

### **Topics**

1. React architecture.
2. JSX and components.
3. Functional components.
4. Props and state.
5. Virtual DOM and reconciliation.
6. useState.
7. useEffect.
8. useRef.
9. Controlled and uncontrolled components.
10. React Router.
11. Forms and validation.
12. API integration.

### **Code example**

```typescript
import { useEffect, useState } from "react";

interface Employee {
    id: number;
    name: string;
}

export default function EmployeeList() {
    const [employees, setEmployees] =
        useState<Employee[]>([]);

    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const controller = new AbortController();

        async function loadEmployees() {
            try {
                const response = await fetch(
                    "/api/employees",
                    { signal: controller.signal }
                );

                if (!response.ok) {
                    throw new Error("API failed");
                }

                const data: Employee[] = await response.json();

                setEmployees(data);
            } catch (error) {
                if ((error as Error).name !== "AbortError") {
                    console.error(error);
                }
            } finally {
                if (!controller.signal.aborted) {
                    setLoading(false);
                }
            }
        }

        loadEmployees();

        return () => controller.abort();
    }, []);

    if (loading) return <p>Loading...</p>;

    return (
        <ul>
            {employees.map(employee => (
                <li key={employee.id}>
                    {employee.name}
                </li>
            ))}
        </ul>
    );
}
```

### **Interview questions**

1. What is Virtual DOM?
2. Props vs state?
3. What is reconciliation?
4. Explain useEffect.
5. What is useRef?
6. Why are keys important?
7. What is component re-rendering?
8. Controlled vs uncontrolled components?
9. How does React Router work?
10. How do you handle API errors?

### **Assignment**

Build Employee Management UI:

- Employee list.
- Add and edit forms.
- Delete confirmation.
- Search and filtering.
- Pagination.
- API integration.
- Loading and error states.

### **Daily mock**

A component renders repeatedly and causes unnecessary API requests. How do you identify and resolve the issue?

## **Day 10 – 14 January: Advanced React and Redux Toolkit**

**Learning objective:** Design scalable React applications and manage application-wide state.

### **Topics**

- useMemo.
- useCallback.
- Custom hooks.
- Context API.
- Redux architecture.
- Redux Toolkit.
- configureStore.
- createSlice.
- useSelector.
- useDispatch.
- createAsyncThunk.
- RTK Query.
- Lazy loading.
- Error boundaries.
- Performance optimization.

### **Redux code**

```typescript
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";

interface Employee {
    id: number;
    name: string;
}

interface EmployeeState {
    employees: Employee[];
    loading: boolean;
}

const initialState: EmployeeState = {
    employees: [],
    loading: false
};

export const fetchEmployees = createAsyncThunk(
    "employees/fetch",
    async () => {
        const response = await fetch("/api/employees");

        if (!response.ok) {
            throw new Error("Failed to load employees");
        }

        return await response.json() as Employee[];
    }
);

const employeeSlice = createSlice({
    name: "employees",
    initialState,
    reducers: {},
    extraReducers: builder => {
        builder
            .addCase(fetchEmployees.pending, state => {
                state.loading = true;
            })
            .addCase(fetchEmployees.fulfilled, (state, action) => {
                state.loading = false;
                state.employees = action.payload;
            })
            .addCase(fetchEmployees.rejected, state => {
                state.loading = false;
            });
    }
});

export default employeeSlice.reducer;
```

### **Interview questions**

1. useMemo vs useCallback?
2. Redux vs Context API?
3. What is Redux Toolkit?
4. What is createAsyncThunk?
5. What is RTK Query?
6. What is a custom hook?
7. How do you optimize React?
8. What is lazy loading?
9. What are error boundaries?
10. How does Redux middleware work?

### **Assignment**

Extend your Employee application:

- Redux Toolkit integration.
- Authentication state.
- Employee CRUD state.
- API loading and error states.
- Custom hooks.
- Route protection.
- Performance optimization.

### **Daily mock**

Your application has 100 components, and several components update whenever a user edits one employee. How would you improve state management and rendering performance?

## **Day 11 – 15 January: Azure core services**

**Learning objective:** Explain how an enterprise .NET application uses Azure services.

### **Topics**

**Azure App Service**

- Hosting .NET applications.
- Deployment slots.
- Scaling.
- Configuration settings.
- Health checks.

**Azure Functions**

- HTTP trigger.
- Timer trigger.
- Service Bus trigger.
- Bindings.
- Retry and failure handling.

**Azure Service Bus**

- Queue vs Topic.
- Subscription.
- Message filters.
- Dead-letter queue.
- Retry.
- Duplicate detection.
- Peek-lock vs receive-and-delete.

**Other services**

- Blob Storage.
- Key Vault.
- Managed Identity.
- Entra ID.

### **Service Bus code**

Illustrative .NET code using the Azure.Messaging.ServiceBus package:

```csharp
using Azure.Messaging.ServiceBus;

public class MessagePublisher
{
    private readonly ServiceBusSender _sender;

    public MessagePublisher(ServiceBusClient client)
    {
        _sender = client.CreateSender("employee-queue");
    }

    public async Task PublishAsync(
        string message,
        CancellationToken cancellationToken)
    {
        var serviceBusMessage =
            new ServiceBusMessage(message)
            {
                ContentType = "application/json"
            };

        await _sender.SendMessageAsync(
            serviceBusMessage,
            cancellationToken);
    }
}
```

For production, also implement message validation, idempotent processing, retries and proper sender/client lifecycle management.

### **Interview questions**

1. App Service vs Azure Functions?
2. Queue vs Topic?
3. What is a dead-letter queue?
4. Explain Peek-Lock mode.
5. How do you handle duplicate messages?
6. What are Service Bus subscriptions?
7. What is Managed Identity?
8. How do you access Key Vault?
9. How do you scale App Service?
10. How do you secure Azure resources?

### **Assignment**

Create an Azure-based employee notification workflow:

1. Employee API receives a request.
2. API publishes a message.
3. Azure Function processes the message.
4. Function stores notification data.
5. Failed messages are monitored through the dead-letter queue.

### **Daily mock**

Your Service Bus message is successfully published, but the consumer doesn't process it. How do you troubleshoot the issue?

## **Day 12 – 16 January: Advanced Azure and monitoring**

**Learning objective:** Prepare for cloud architecture and production-support questions.

### **Topics**

- Azure Data Factory.
- Azure Cosmos DB.
- Azure SQL.
- Application Insights.
- Azure Monitor.
- Log Analytics.
- KQL.
- Distributed tracing.
- Availability monitoring.
- Dependency tracking.
- Managed Identity vs Service Principal.
- Azure Load Balancer vs Application Gateway.

### **KQL practice**

Find failed requests:

```kusto
requests
| where timestamp > ago(24h)
| where success == false
| project timestamp, name, resultCode, duration
| order by timestamp desc
```

Find exceptions:

```kusto
exceptions
| where timestamp > ago(24h)
| summarize Total=count() by type
| order by Total desc
```

### **Interview questions**

1. What is Application Insights?
2. How do you monitor API performance?
3. What is distributed tracing?
4. What is Log Analytics?
5. What is KQL?
6. Azure SQL vs Cosmos DB?
7. What is Azure Data Factory?
8. How do you troubleshoot Function failures?
9. What is Managed Identity?
10. Load Balancer vs Application Gateway?

### **Assignment**

- Integrate Application Insights with your .NET API.
- Generate an intentional exception.
- Track failed dependencies.
- Write five KQL queries.
- Create a basic production troubleshooting document.

### **Daily mock**

Your API returns HTTP 500 intermittently, but developers cannot reproduce the issue locally. Explain how you would use Application Insights and distributed tracing to investigate.

## **Day 13 – 17 January: Azure DevOps, Docker and Kubernetes**

**Learning objective:** Explain a complete CI/CD process from source code to production.

### **Topics**

**Azure DevOps**

- CI/CD.
- YAML pipelines.
- Hosted vs self-hosted agents.
- Agent pools.
- Build artifacts.
- Stages and jobs.
- Variables and variable groups.
- PR policies.
- Branch protection.
- Test execution.
- Code coverage.
- Deployment approvals.

**Docker**

- Images and containers.
- Dockerfile.
- Docker Compose.
- Multi-stage builds.
- Volumes and networking.

**Kubernetes**

- Pods.
- Deployments.
- Services.
- Ingress.
- ConfigMaps.
- Secrets.
- Scaling.
- Rolling updates.

### **Dockerfile example**

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY . .
RUN dotnet restore
RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app

COPY --from=build /app/publish .

EXPOSE 8080

ENTRYPOINT ["dotnet", "EmployeeApi.dll"]
```

### **Azure DevOps YAML example**

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: UseDotNet@2
  inputs:
    packageType: sdk
    version: '8.x'

- script: dotnet restore
  displayName: Restore

- script: dotnet build --configuration Release
  displayName: Build

- script: dotnet test --configuration Release
  displayName: Test

- script: dotnet publish -c Release -o $(Build.ArtifactStagingDirectory)
  displayName: Publish
```

### **Interview questions**

1. CI vs CD?
2. Explain YAML pipeline.
3. Hosted vs self-hosted agent?
4. What is an agent pool?
5. How do you implement PR policies?
6. What is Docker?
7. Image vs container?
8. Explain multi-stage builds.
9. What is Kubernetes?
10. Pod vs Deployment vs Service?
11. ConfigMap vs Secret?
12. How do you roll back a deployment?

### **Assignment**

Create a pipeline for your Employee API:

- Restore.
- Build.
- Unit tests.
- Publish artifact.
- Docker image build.
- Deployment stage with approval.

### **Daily mock**

Your pipeline works locally but fails on a hosted agent. Explain how you investigate dependencies, environment variables, permissions and build configuration.

## **Day 14 – 18 January: Architecture, design patterns and testing**

**Learning objective:** Demonstrate senior-level architectural thinking.

### **Topics**

**Architecture**

- Monolithic vs microservices.
- N-tier architecture.
- Clean Architecture.
- CQRS.
- Repository and Unit of Work.
- Event-driven architecture.
- API Gateway.
- Distributed caching.
- Scalability and resilience.

**Design patterns**

- Singleton.
- Factory.
- Strategy.
- Repository.
- Decorator.
- Dependency Injection.

**Testing**

- xUnit.
- NUnit.
- Moq.
- Unit tests.
- Integration tests.
- Test coverage.
- Test isolation.

### **Clean Architecture structure**

```plaintext

EmployeeManagement/
|
|-- Domain/
|   |-- Entities/
|   |-- Interfaces/
|
|-- Application/
|   |-- Services/
|   |-- DTOs/
|   |-- Features/
|
|-- Infrastructure/
|   |-- Persistence/
|   |-- Repositories/
|
|-- API/
|   |-- Controllers/
|   |-- Middleware/
|
|-- Tests/
    |-- UnitTests/
    |-- IntegrationTests/

```

**Important:** Domain should not depend on Infrastructure or API. Infrastructure implements interfaces defined by inner layers.

### **Unit test example**

```csharp
public class SalaryService
{
    public decimal CalculateBonus(decimal salary)
    {
        if (salary < 0)
            throw new ArgumentException("Invalid salary");

        return salary * 0.10m;
    }
}
```

```csharp
public class SalaryServiceTests
{
    [Fact]
    public void CalculateBonus_ReturnsTenPercent()
    {
        var service = new SalaryService();

        var result = service.CalculateBonus(100000);

        Assert.Equal(10000m, result);
    }
}
```

### **Interview questions**

1. Clean Architecture vs N-tier?
2. Microservices vs monolith?
3. What is CQRS?
4. What is Unit of Work?
5. What is Strategy pattern?
6. What is Factory pattern?
7. What is event-driven architecture?
8. How do microservices communicate?
9. How do you handle distributed transactions?
10. Unit testing vs integration testing?
11. What is mocking?
12. How do you design scalable applications?

### **Assignment**

Create HLD and LLD for an Employee Management System.

Include:

- React frontend.
- .NET API.
- SQL Server.
- Authentication.
- Service Bus.
- Azure Functions.
- Monitoring.
- CI/CD.
- Failure handling.

### **Daily mock**

Design an employee onboarding application that supports 10,000 employees, sends notifications asynchronously and provides audit history. Explain your architecture and trade-offs.

## **Day 15 – 19 January: Final senior-level interview simulation**

**Learning objective:** Convert your technical knowledge into confident interview performance.

### **Session 1: Technical interview – 60 minutes**

- 15 minutes C#.
- 15 minutes Web API.
- 15 minutes EF Core and SQL.
- 15 minutes coding.

### **Session 2: React interview – 45 minutes**

- React hooks.
- Redux.
- TypeScript.
- API integration.
- Performance.

### **Session 3: Azure and DevOps – 45 minutes**

- Service Bus.
- Functions.
- App Service.
- Key Vault.
- CI/CD.
- Docker.

### **Session 4: Architecture – 45 minutes**

- HLD.
- LLD.
- Microservices.
- CQRS.
- Resilience.
- Scalability.

### **Session 5: Project explanation – 45 minutes**

Prepare a complete explanation of your previous project:

1. Business problem.
2. Application architecture.
3. Your responsibilities.
4. Technology selection.
5. Database design.
6. Azure integration.
7. CI/CD process.
8. Production challenges.
9. Performance optimization.
10. Security and monitoring.

**Final assignment:** Record yourself answering a 30-minute technical interview. Review your clarity, technical accuracy and ability to explain trade-offs.

# **4. Senior .NET Full Stack – 35 important interview questions with answers**

These are the questions I want you to prepare especially well. They cover concepts frequently explored in senior-level interviews.

## **C# and .NET – Questions 1–10**

**1. What is the difference between IEnumerable and IQueryable?**

- IEnumerable works with in-memory collections and executes LINQ-to-Objects.
- IQueryable represents a query that can be translated by a query provider, such as EF Core into SQL.
- IQueryable is useful when filtering and projection should happen at the database.

**2. What is dependency injection?**

Dependency Injection provides dependencies from outside a class instead of constructing them internally. It reduces coupling and improves testability.

**3. Explain Singleton, Scoped and Transient.**

- Singleton: one instance for the application lifetime.
- Scoped: one instance per DI scope, usually an HTTP request.
- Transient: new instance each time resolved.

**4. What is async/await?**

Async/await allows asynchronous operations without blocking the calling thread while waiting for I/O. It improves scalability for operations such as database and HTTP calls.

**5. Task vs Thread?**

A Thread represents an execution thread. Task represents an asynchronous operation and can be scheduled on the thread pool. A Task does not necessarily own a dedicated thread.

**6. What is garbage collection?**

.NET GC automatically manages managed memory, identifying objects no longer reachable and reclaiming their memory. It uses generations 0, 1 and 2.

**7. What is boxing and unboxing?**

Boxing converts a value type to an object reference. Unboxing extracts the value type from the boxed object.

**8. What is a delegate?**

A delegate is a type-safe reference to a method. It supports callbacks and event-driven programming.

**9. Abstract class vs interface?**

An abstract class supports shared implementation and instance state. An interface defines a contract and supports multiple interface implementations.

**10. What is SOLID?**

Five object-oriented design principles that improve maintainability, extensibility and separation of responsibilities.

## **ASP.NET Core – Questions 11–16**

**11. Explain ASP.NET Core request pipeline.**

HTTP requests pass through configured middleware components. Middleware can inspect, modify, handle or forward requests to subsequent middleware and endpoints.

**12. Middleware vs filters?**

Middleware operates in the HTTP request pipeline. Filters operate within MVC action execution and can interact with controller/action-specific behavior.

**13. How do you implement global exception handling?**

Use centralized exception-handling middleware, log exceptions with correlation information and return consistent error responses, preferably using ProblemDetails.

**14. Authentication vs authorization?**

Authentication verifies who the user is. Authorization determines what that authenticated user is allowed to access.

**15. How do you improve API performance?**

- Database query optimization.
- Appropriate indexing.
- Pagination.
- Asynchronous I/O.
- Caching.
- Avoiding N+1 queries.
- Reducing unnecessary payloads.
- Monitoring latency and dependencies.

**16. How do you secure an API?**

Use HTTPS, JWT or appropriate identity protocols, authorization policies, input validation, rate limiting, secure secret management and appropriate CORS configuration.

## **SQL Server and EF Core – Questions 17–23**

**17. Clustered vs non-clustered index?**

A clustered index defines the physical organization of table data at the leaf level. A non-clustered index maintains a separate structure with references to the underlying rows.

**18. What is a deadlock?**

A deadlock happens when transactions wait on each other's resources in a circular dependency. SQL Server selects a victim transaction to resolve it.

**19. What is the N+1 query problem?**

One query loads a parent collection and additional queries load related records individually. This creates excessive database round trips. Projection, suitable eager loading and query redesign can solve it.

**20. EF Core vs Dapper?**

EF Core provides ORM features, change tracking and LINQ. Dapper is a lightweight micro-ORM offering more direct SQL control. Choose based on complexity, performance and maintainability.

**21. What is AsNoTracking?**

It tells EF Core not to track returned entities for changes, reducing tracking overhead for read-only queries.

**22. What are SQL window functions?**

Functions that calculate values across related rows without collapsing them into grouped rows. Examples include ROW_NUMBER, RANK, DENSE_RANK and SUM OVER.

**23. How do you optimize a slow SQL query?**

Inspect the execution plan, check indexes and statistics, reduce unnecessary scans and joins, avoid retrieving unused columns, examine parameter sensitivity and measure changes.

## **React and TypeScript – Questions 24–28**

**24. What is Virtual DOM?**

A representation of UI structure that React uses to calculate updates and reconcile changes with the actual DOM.

**25. useMemo vs useCallback?**

- useMemo caches a calculated value.
- useCallback caches a function reference.

Both help avoid unnecessary work when used in appropriate situations.

**26. Redux vs Context API?**

Context provides a mechanism for passing values through component trees. Redux provides centralized state management, structured updates, middleware and development tools.

**27. What is useEffect?**

A React hook for synchronizing a component with external systems, such as subscriptions, network requests and browser APIs. Its dependency list controls when the effect re-runs.

**28. Type vs interface in TypeScript?**

Both define types. Interfaces are extendable and support declaration merging. Type aliases also support unions, intersections and more complex type expressions.

## **Azure, DevOps and architecture – Questions 29–35**

**29. Azure Service Bus Queue vs Topic?**

Queue delivers messages to a single competing consumer group. Topic supports publish-subscribe, allowing multiple subscriptions to receive matching messages.

**30. What is a Dead Letter Queue?**

A separate message subqueue for messages that cannot be successfully processed or have been explicitly dead-lettered. It requires monitoring and a recovery strategy.

**31. What is Managed Identity?**

An Azure identity automatically managed by the platform, allowing supported resources to authenticate to other Azure services without storing application credentials.

**32. What is CI/CD?**

Continuous Integration automates integrating and validating code changes. Continuous Delivery or Deployment automates preparing or releasing validated changes to environments.

**33. Docker image vs container?**

An image is a packaged template containing application code and dependencies. A container is a running or created instance of that image.

**34. What is CQRS?**

Command Query Responsibility Segregation separates operations that change state from operations that read state. It can support independent optimization, but adds complexity.

**35. Microservices vs monolithic architecture?**

A monolith deploys the application as one unit. Microservices divide functionality into independently deployable services, but introduce distributed communication, monitoring and data consistency challenges.

# **5. Your practical capstone project**

I strongly recommend using one project throughout the 15 days rather than building separate small projects every day.

## **Employee Management System**

Main interview project

[Innowise - HR Management dashboard / HR Web app by Gurvinder Singh on Dribbble](https://images.openai.com/static-rsc-4/0Jbk3n6c5LNGK87qs1y22wC0J97IORRP_tKW4kJE4DR3DbLPse7O-eSDc7WEVarXgxRN9izeVPNdFNOlBHdJzpKiayuuP3eFa4lu4GwoM6IiazRJ6kIK3m7f8SwP5rMBA7OyjgkP4GE7I_cxtuTXv3YV80HYyaP4fVJqzrmn6Jw?purpose=inline)

[dribbble.com](https://dribbble.com/shots/25451922-Innowise-HR-Management-dashboard-HR-Web-app?utm_source=chatgpt.com)

**Technology stack**

**Frontend**

React + TypeScript + Redux Toolkit

**Backend**

.NET Web API + C#

**Database**

SQL Server + EF Core + Dapper

**Cloud**

Azure App Service + Service Bus

**Security**

JWT + Role-based authorization

**Deployment**

Docker + Azure DevOps

**Features to implement**

- Employee CRUD.
- Department management.
- Login and role-based access.
- Search, filter and pagination.
- Stored procedures.
- Background notification using Service Bus and Functions.
- Logging and exception handling.
- Unit and integration tests.
- CI/CD pipeline.

**Daily project mapping**

| Day   | Project deliverable                     |
| ----- | --------------------------------------- |
| 1–2   | Domain classes and service abstractions |
| 3–4   | Web API and authentication              |
| 5–6   | Database and data access                |
| 7     | Backend integration                     |
| 8–10  | React frontend                          |
| 11–12 | Azure integration and monitoring        |
| 13    | Containerization and pipeline           |
| 14    | Architecture and testing                |
| 15    | Complete application explanation        |

# **6. Best resources to study**

Avoid jumping between too many YouTube videos. Use one primary resource per technology and official documentation for reference.

| Technology   | Primary learning resource                                                                                 |
| ------------ | --------------------------------------------------------------------------------------------------------- |
| C#           | [Microsoft C#](https://learn.microsoft.com/en-us/dotnet/csharp/?utm_source=chatgpt.com)                   |
| .NET         | [ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/?utm_source=chatgpt.com)                     |
| EF Core      | [EF Core](https://learn.microsoft.com/en-us/ef/core/?utm_source=chatgpt.com)                              |
| SQL          | [HackerRank SQL](https://www.hackerrank.com/domains/sql?utm_source=chatgpt.com)                           |
| React        | [React Learn](https://react.dev/learn?utm_source=chatgpt.com)                                             |
| TypeScript   | [TypeScript handbook](https://www.typescriptlang.org/docs/?utm_source=chatgpt.com)                        |
| Redux        | [Redux Toolkit](https://redux-toolkit.js.org/tutorials/overview?utm_source=chatgpt.com)                   |
| Azure        | [Microsoft Azure Learn](https://learn.microsoft.com/en-us/training/azure/?utm_source=chatgpt.com)         |
| Azure DevOps | [Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/?utm_source=chatgpt.com)                    |
| Docker       | [Docker tutorials](https://docs.docker.com/get-started/?utm_source=chatgpt.com)                           |
| Kubernetes   | [Kubernetes tutorials](https://kubernetes.io/docs/tutorials/?utm_source=chatgpt.com)                      |
| Architecture | [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/?utm_source=chatgpt.com) |

**Coding practice**

- [LeetCode – coding questions](https://leetcode.com/problemset/?utm_source=chatgpt.com)
- [HackerRank – C# and SQL](https://www.hackerrank.com/?utm_source=chatgpt.com)
- [GeeksforGeeks – interview questions](https://www.geeksforgeeks.org/?utm_source=chatgpt.com)
- [Frontend interview handbook](https://www.frontendinterviewhandbook.com/?utm_source=chatgpt.com)
- [Design patterns](https://refactoring.guru/design-patterns?utm_source=chatgpt.com)

# **7. Daily progress tracker**

**15-day completion**

# **0/15**

**Day 1: C# and OOP**

5 Jan 2027

**Day 2: Advanced C# and LINQ**

6 Jan 2027

**Day 3: ASP.NET Core Web API**

7 Jan 2027

**Day 4: Security and JWT**

8 Jan 2027

**Day 5: EF Core and Dapper**

9 Jan 2027

**Day 6: SQL Server**

10 Jan 2027

**Day 7: Backend mock interview**

11 Jan 2027

**Day 8: JavaScript and TypeScript**

12 Jan 2027

**Day 9: React fundamentals**

13 Jan 2027

**Day 10: Redux and advanced React**

14 Jan 2027

**Day 11: Azure core services**

15 Jan 2027

**Day 12: Advanced Azure**

16 Jan 2027

**Day 13: DevOps and Docker**

17 Jan 2027

**Day 14: Architecture and testing**

18 Jan 2027

**Day 15: Final mock interview**

19 Jan 2027

**Daily weak-topic notes**

&#x20;Copy my progress

# **8. How we will conduct your mock interviews**

I recommend three major mock interviews:

- **11 January:** Backend developer interview.
- **18 January:** Full-stack and architecture interview.
- **19 January:** Complete senior developer interview.

For each mock, answer without looking at notes. Explain your reasoning, write code where required and discuss alternatives.

My suggested evaluation criteria:

| Skill                   | Weight |
| ----------------------- | ------ |
| C# and .NET             | 25%    |
| SQL and EF Core         | 20%    |
| React and TypeScript    | 20%    |
| Azure and DevOps        | 15%    |
| Architecture and design | 15%    |
| Communication           | 5%     |

Aim for at least 75% overall, with no major weakness in any core area.

## **My final advice**

Aman, don't treat these 15 days as a video-watching challenge. Treat them as a real interview bootcamp.

Your practical experience with .NET, React, Azure, SQL and production support is valuable. The objective is to bring all that experience back into interview-ready shape.

**One more thing:** I suggest we use this conversation as your daily preparation classroom. Start with Day 1, and we can go topic by topic with explanations, complete code, exercises, answers and a mock interview rather than trying to memorize the entire syllabus.

Your first target for 5 January: **C# fundamentals, OOP and SOLID – explain confidently, code independently and answer scenario-based questions.**