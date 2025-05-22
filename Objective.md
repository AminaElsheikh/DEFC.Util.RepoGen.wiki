# 🎯 Objective

The primary goal of **DEFC.Util.RepoGen** is to simplify and automate the implementation of the **Repository** and **Unit of Work** design patterns in .NET applications that rely on **SQL Server stored procedures**.

## Why RepoGen?

Writing repository classes and mapping stored procedures manually is time-consuming, error-prone, and repetitive—especially in enterprise-level applications. This tool solves those issues by:

- ✅ Automatically generating repositories mapped to stored procedures (SPs)
- ✅ Implementing a fully structured, clean architecture
- ✅ Supporting multiple folder structure models (default, layered, hexagonal, and custom)
- ✅ Reducing human error and enforcing consistency across projects

---

## 🔍 Use Cases

| Use Case | How RepoGen Helps |
|----------|-------------------|
| 🧱 Enforce architecture | Generates code in well-organized folders with separation of concerns |
| 🌀 Accelerate development | Eliminates boilerplate code and speeds up repository creation |
| 🧬 Stored procedures integration | Connects to SQL Server and maps stored procedures into repositories |
| ⚙️ DevOps friendly | Fully CLI-based; integrates into scripts or batch operations |
| 🔐 Secure environments | Runs entirely offline with no external dependencies |

---

## Example

Manually writing this:
```csharp
public class OrderRepository : IOrderRepository
{
    public IEnumerable<Order> GetAllOrders() 
    {
        // Execute stored procedure
    }
}
```