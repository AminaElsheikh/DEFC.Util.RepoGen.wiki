# 🛠️ Installation

Follow these steps to install and set up **DEFC.Util.RepoGen** for your project.


## 🔌 Supported Technologies
The tool is designed to work seamlessly within modern .NET environments using clean architecture principles.

### 🗄️ Database Providers
- Microsoft SQL Server *(current supported provider)*

> ⚠️ **Important on Other Databases**
> `DEFC.Util.RepoGen` does **not support PostgreSQL or MySQL** because:
>
> - These databases do not provide the same stored procedure metadata needed for automated mapping.
> - Their procedural SQL dialects differ significantly from T-SQL (used in SQL Server).
> - The tool is tightly coupled to SQL Server’s stored procedure introspection capabilities.
>
> ⚠️ **Important:** For PostgreSQL or MySQL, consider using EF Core’s model- or code-first patterns instead.

### ⚙️ .NET Versions
- ✅ From .NET 6+
 
### 🧱 Design Patterns Used
- **Repository Pattern** – abstracts data access and encapsulates business logic interactions.
- **Unit of Work** – coordinates the writing out of changes and maintains transactional integrity.
- **Command Pattern** (CLI-based) – the tool is built around modular command-line operations.
- **Separation of Concerns** – enforces clean boundaries between infrastructure and domain logic.

> 💡 **Important:** The tool helps teams enforce these patterns consistently across the codebase, especially when working with stored procedures.

### 🖥️ Recommended Execution Environments
You can run the tool using any of the following:

- **Developer PowerShell for Visual Studio** *(`recommended`)* — provides better visualization and output formatting.
- **.NET CLI** from terminal or command prompt *(`recommended`)* — provides better visualization and output formatting.
- **Package Manager Console** in Visual Studio.

> 💡 **Important:** For best experience and readability, use **Developer PowerShell** or **.NET CLI**.
![PS](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/blob/main/Img/CLI.png)


## 🛠️ Prerequisites
- Install the following NuGet packages:
  - `Microsoft.Data.SqlClient`
  - `Microsoft.EntityFrameworkCore.SqlServer`
  - `Microsoft.EntityFrameworkCore` 

## 📦 Installation
Install the NuGet Package **DEFC.Util.RepoGen** with version **1.0.0-beta** using the following command:
```bash
dotnet new tool-manifest
```
```bash
dotnet tool install --local DEFC.Util.RepoGen --version 1.0.0-beta
```
## 🔧 RepoGen.json – Tool Configuration

The `RepoGen.json` file is the primary configuration file used by the `DEFC.Util.RepoGen` tool. It allows you to customize key settings that define how the tool interacts with your database and structures the generated code.
