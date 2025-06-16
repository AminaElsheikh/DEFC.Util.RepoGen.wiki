
## ℹ️ Welcome to the DEFC.Util.RepoGen! 

![NuGet](https://img.shields.io/nuget/v/DEFC.Util.RepoGen?label=NuGet&style=flat-square)
![License](https://img.shields.io/badge/license-Elastic%202.0-blue.svg?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-6+-blue?style=flat-square)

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


## 🚧 Beta Version Notice
> **🔬 This is a Beta Release**
> `DEFC.Util.RepoGen` is currently in beta and under active testing. While it is functional and ready for 
> practical use, we are still refining and improving the tool based on user feedback.

We invite developers and teams to **test the tool** in real-world scenarios and help us identify bugs, edge cases, or areas for improvement.
Your feedback is valuable and will directly contribute to shaping the **final stable release**.

### 🧪 How You Can Help:

- Try using the tool in a real .NET project
- Report issues or bugs via the [GitHub Issues page](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/issues)
- Share suggestions or improvements
- Contribute usage scenarios or sample batch files
> 🙏 Thank you for supporting the development of `DEFC.Util.RepoGen`. 
> Let’s build something great together!

## ⚠️ Scope Notice
> **DEFC.Util.RepoGen** is best suited for **single-project solutions** or smaller-scale applications where 
> repository, unit of work, and stored procedure mapping can all reside within a unified project structure.
> For **enterprise-scale, multi-project solutions** (e.g., API, Application, Domain, Infrastructure as separate projects), 
> we’re excited to announce that DEFC.Util.RepoGen.Enterprise is **coming soon**. It will offer advanced support for modular architectures, 
> cross-project generation, and enterprise-grade customization.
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
| [⚙️ Step-by-step practice sample with MODEL_CUSOM guide](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Step-by-step-practice-sample-with-MODEL_CUSTOM-guide) | Store App Sample using CUSOM model|
| [❓ FAQ](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/FAQ) | Frequently Asked Questions |

---
 ## 🚀 Benefits
- **Reduced Boilerplate**: Developers don't need to manually create the repository and methods for every stored procedure. The tool can automatically generate them.
- **Enforces Clean Architecture**: The separation of concerns between database operations (in the repository) and business logic (in the service) is maintained.
- **Promotes Maintainability**: When working with stored procedures, the tool keeps the codebase more organized and easier to maintain, as the SP logic is encapsulated in the repository.
- **Speeds Up Development**: Instead of writing repetitive code, developers can focus more on writing business logic by using the generated repositories.
---
## 🛠️ Key Features

- ✅ **Automatic Repository Generation** – Generates repository classes mapped to SQL Server stored procedures.
- ✅ **Unit of Work Integration** – Creates a `UnitOfWork` class to manage transactions across repositories.
- ✅ **Stored Procedure Mapping** – Automates method creation inside repositories that correspond to stored procedures.
- ✅ **CRUD Generator** – Generates full CRUD (Create, Read, Update, Delete) logic and models for SQL tables.
- ✅ **Clean Architecture Support** – Supports multiple folder structures: Clean, Layered, Hexagonal, or Custom.
- ✅ **Batch Command Execution** – Run multiple operations from a JSON batch script.
- ✅ **Dynamic DTO & Model Generation** – Generates Data Transfer Objects and domain models from stored procedures or tables.
- ✅ **Endpoint Creation** – Auto-generates RESTful controller endpoints (e.g., POST, GET, PUT, DELETE) alongside SP and CRUD mappings.
- ✅ **Offline & Secure** – Operates fully offline with no external calls or telemetry.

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



