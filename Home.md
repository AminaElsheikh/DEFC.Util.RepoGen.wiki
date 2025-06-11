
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

## 🚀 Key Benefits
- 🛠️ Automates repository and UoW generation mapped to SPs
- 🧱 Enforces clean architecture via configurable structure models
- 💨 Speeds up development and reduces repetitive boilerplate
- 🧪 Ensures testability, modularity, and future-proofing

---

## 🔗 Related Packages
- [DEFC.Util.DataValidation](https://www.nuget.org/packages/DEFC.Util.DataValidation)
- [DEFC.Util.Generator](https://www.nuget.org/packages/DEFC.Util.Generator)

---

> 💬 For help or contribution, visit the [Issues](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/issues) page or [Contact the Author](https://www.linkedin.com/in/amina-el-sheikh-05254884/)

