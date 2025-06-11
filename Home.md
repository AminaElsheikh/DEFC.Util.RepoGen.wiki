
## ℹ️ Welcome to the DEFC.Util.RepoGen wiki! 

**DEFC.Util.RepoGen** is one of **DEFC utilities** packages. It is a .NET CLI tool and NuGet package that helps developers quickly generate **repositories** and **Unit of Work** classes 
that **map** to **SQL Server stored procedures(SP)**. It is designed to automate repetitive tasks, reduce boilerplate code, and maintain a 
clean architecture within .NET applications.

This tool empowers development teams to enforce consistent patterns, improve productivity, and accelerate the creation of scalable 
applications that interact with databases via stored procedures.

The tool organizes generated code into seven main folders to promote clean architecture and maintainability:

- **Repositories** – Concrete implementations for data access operations.
- **IRepositories** – Interfaces defining repository contracts.
- **DbContext** – Centralized configuration and connection management.
- **UnitOfWork** – Coordinates transactional operations across repositories.
- **Models** – Domain entities mapped to database structures.
- **DTOs** – Data transfer objects for client-facing and API-layer interactions.
- **Services** – Business logic and application service layer implementations.

> ✅ Created by **Amina El-Sheikh**

---

## 📚 Documentation Index

| Section | Description |
|--------|-------------|
| [🎯 Objective](Objective) | Why the tool exists and what problems it solves |
| [📦 Installation](Installation) | How to install and configure the tool |
| [🔧 RepoGen.json](Configuration) | Explanation of the configuration file |
| [📁 Folder Structure Models](Folder-Structure) | Default and custom structure models |
| [🏁 Usage Guide](Usage) | Full CLI command reference |
| [🔒 Security](Security) | Offline privacy & execution assurance |
| [🐞 Troubleshooting](Troubleshooting) | Error handling and common issues |
| [💡 Examples](Examples) | Sample usage and starter projects |
| [📝 License](License) | Elastic License 2.0 terms |
| [📝 RepoGen CLI Commands Table](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/RepoGen-CLI-Commands-Table) | Table with commands and Usage |
| [📝 RepoGen CLI Shorthands Table](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/RepoGen-CLI-Shorthands-Table) | Table with Shorthands |
| [⚙️ Step-by-step practice sample guide](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Step-by-step-practice-sample-guide) | Store App Sample |
| [⚙️ Step-by-step practice sample with MODEL_CUSOM guide](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Step-by-step-practice-sample-with-MODEL_CUSOM-guide) | Store App Sample using CUSOM model|
| [❓ FAQ](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/FAQ) | Frequently Asked Questions |

---

## 🎯 Objective
NuGet tool that implements the **repository** and **unit of work** patterns by automating the creation of repositories mapped to database **stored procedures (SPs)**. This enhances developer productivity and helps maintain clean architecture in .NET applications.

## 🚀 Benefits
- **Reduced Boilerplate**: Developers don't need to manually create the repository and methods for every stored procedure. The tool can automatically generate them.
- **Enforces Clean Architecture**: The separation of concerns between database operations (in the repository) and business logic (in the service) is maintained.
- **Promotes Maintainability**: When working with stored procedures, the tool keeps the codebase more organized and easier to maintain, as the SP logic is encapsulated in the repository.
- **Speeds Up Development**: Instead of writing repetitive code, developers can focus more on writing business logic by using the generated repositories.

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

---

## 🚀 Key Benefits
- 🛠️ Automates repository and UoW generation mapped to SPs
- 🧱 Enforces clean architecture via configurable structure models
- 💨 Speeds up development and reduces repetitive boilerplate
- 🧪 Ensures testability, modularity, and future-proofing

---
## 📞 Contact
If you have any questions, feedback, or need support, feel free to reach out:

- **GitHub**: [AminaElSheikh](https://github.com/AminaElSheikh)
- **LinkedIn**: [Amina El-Sheikh](https://www.linkedin.com/in/amina-el-sheikh-05254884/)
## 🐞 Issues
If you encounter any bugs, have suggestions for new features, or need assistance with the tool, please open an issue in the GitHub repository.

### How to Report an Issue
1. **Check Existing Issues**: Before creating a new issue, please search through the [existing issues](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/issues) to see if your problem or question has already been addressed.
2. **Provide Detailed Information**: When creating a new issue, provide as much detail as possible. Include information like:
   - The version of the tool you're using
   - A description of the problem or feature request
   - Steps to reproduce the issue (if applicable)
   - Any error messages or logs
3. **Feature Requests**: If you'd like to request a new feature or improvement, feel free to create an issue with a description of the functionality you'd like to see.

> It’s helpful if you can also attach an image or screenshot of the issue to provide more context.


### How to Contribute
If you're interested in contributing to the project, please follow these guidelines:
1. **Fork the Repository**: Start by forking the project on GitHub.
2. **Clone Your Fork**: Clone your fork to your local machine and create a new branch.
3. **Make Your Changes**: Implement the changes or fix the bug you want to contribute.
4. **Commit Your Changes**: Commit your changes to your branch.
5. **Open a Pull Request**: Once you're ready, open a pull request to the main repository. Please ensure that your PR is well-documented and includes relevant information (e.g., fixes for bugs or explanations for new features).

We welcome contributions and feedback to improve the tool!

---

## 🔗 Related Packages
- [DEFC.Util.DataValidation](https://www.nuget.org/packages/DEFC.Util.DataValidation)
- [DEFC.Util.Generator](https://www.nuget.org/packages/DEFC.Util.Generator)

---

> 💬 For help or contribution, visit the [Issues](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/issues) page or [Contact the Author](https://www.linkedin.com/in/amina-el-sheikh-05254884/)

