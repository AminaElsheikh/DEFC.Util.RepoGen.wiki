
## 📁 Folder Structure Models

`DEFC.Util.RepoGen` supports multiple folder structure models that enforce clean, maintainable architectures by default.  
You can define your preferred structure via the `FoldersStructureModel` property in your `RepoGen.json` configuration file.

Below are the supported models:

---

### 🧱 `MODEL_1` – Default (Clean Architecture Inspired)

Ideal for small to medium-sized applications that follow the **clean architecture** pattern with clear separation of concerns.

✅ **Use When**:
- You want rapid setup, a simple layered structure, and maintainable code organization.
- You're building MVPs, prototypes, or smaller-scale systems where full enterprise layering is unnecessary.
![MODEL_1](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/blob/main/Img/MODEL_1.png)
---

### 🧱 `MODEL_2` – Layered Architecture

Follows a classic **layered architecture** with distinct separation between **Presentation**, **Application**, **Domain**, and **Infrastructure**.

✅ **Use When**:

- You're building a medium to large ASP.NET Core application
- You want to follow Clean Architecture and SOLID
- You may later extract microservices or modules
- You care about separation of concerns, unit testing, and future scalability

![MODEL_2](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/blob/main/Img/MODEL_2.png)

---

### 🧱 `MODEL_3` – Hexagonal Architecture (Ports & Adapters)

Implements **Hexagonal (a.k.a. Onion) Architecture**, placing business logic at the core and isolating infrastructure via ports and adapters.

✅ **Use When**:

- Large enterprise apps
- Domain-Driven Design (DDD)
- Multi-developer teams
- Apps where external systems (APIs, DBs) may change
- Apps that require high test coverage and long-term maintainability

![MODEL_3](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/blob/main/Img/MODEL_3.png)

---

### 🧱 `MODEL_CUSTOM` – Custom User-Defined Structure

[`MODEL_CUSTOM`](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Step-by-step-practice-sample-with-MODEL_CUSTOM-guide) allows you to define your **own folder structure** to fit your specific project architecture. 
This model is designed for advanced users or teams that already follow a customized layout and want to integrate `RepoGen` seamlessly.

✅ **Use When**:
- You have an existing architecture not covered by the default models.
- You require full control over the names and hierarchy of folders.
- You are integrating RepoGen into a legacy or uniquely structured project.

---

#### 🗂️ `custom_model.json`

This file defines your custom folder structure. Below is a basic example:

```json
{
  // This file defines the custom project folder structure.
  // You can add nested folders using "Children" arrays.
  // Required folders must exist to satisfy the structure mapping.

  "Structure": [
    { "Name": "DBContext" },     // Folder for database context files
    { "Name": "DTOs" },          // Folder for Data Transfer Objects
    { "Name": "Interfaces" },    // Folder for repository interfaces
    { "Name": "Models" },        // Folder for domain or EF models
    { "Name": "Repositories" },  // Folder for concrete repositories
    { "Name": "Services" },      // Folder for service layer classes
    { "Name": "UnitOfWork" }     // Folder for unit of work implementation

    // Example of a nested structure:
    // {
    //   "Name": "Core",
    //   "Children": [
    //     { "Name": "Repositories" },
    //     { "Name": "Services" }
    //   ]
    // }
  ]
}

```
> 💡 **Important:** You can define **nested folders** using the `Children` property to represent complex, hierarchical structures.
#### 🗂️ `structure_mapper.json`
This file maps required logical components to the folders defined in your structure:
```json
{
  // RequiredMappings define the logical folders your application MUST include.
  // Each key is a required logical role (like 'DTOs'), and the value is the actual folder name in your structure.

  "RequiredMappings": {
    "DbContext": "DBContext",         // This folder represents EF DbContext files
    "DTOs": "DTOs",                   // This folder represents DTOs
    "IRepositories": "Interfaces",    // This folder represents repository interfaces
    "Models": "Models",               // This folder represents models/entities
    "Repositories": "Repositories",   // This folder represents concrete repo implementations
    "Services": "Services",           // This folder represents business/service layer
    "UnitOfWork": "UnitOfWork"        // This folder represents unit of work class
  }
}

```
> 💡 **Important:** All required mappings must be defined for the tool to operate correctly.  
#### 🛠️ Activating MODEL_CUSTOM
To use this model, update your `RepoGen.json` configuration file:
```json
{
  "FoldersStructureModel": "MODEL_CUSTOM"
}

```
Then, apply your custom folder structure by running:
```bash
dotnet tool run RepoGen structure set

```
### 🛠️ Switching Folder Structure

To apply a specific structure, update your `RepoGen.json` configuration:

```json
{
  "FoldersStructureModel": "MODEL_2"
}
```
---

### 🧩 Choosing a Structure

| Model     | Ideal For                         | Separation Level | Complexity |
|-----------|-----------------------------------|------------------|------------|
| `MODEL_1` | Simple projects, quick start      | Medium           | Low        |
| `MODEL_2` | Enterprise/layered applications   | High             | Medium     |
| `MODEL_3` | Domain-driven, microservices apps | Very High        | High       |
| `MODEL_CUSTOM`| Custom legacy or advanced architectures|	Custom |Variable    |

> 💡 **Important:** If you're switching from one structure model to another, manually delete any previously generated folders to avoid conflicts,
 then run the structure setup command again.
```bash
dotnet tool run RepoGen structure set
```
