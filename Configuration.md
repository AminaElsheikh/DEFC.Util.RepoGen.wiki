
## 🔧 RepoGen.json – Tool Configuration

The `RepoGen.json` file is the primary configuration file used by the `DEFC.Util.RepoGen` tool. It allows you to customize key settings that define how the tool interacts with your database and structures the generated code.

### Dynamic Creation of `RepoGen.json`
When you first initialize the tool with the following command:

```bash
dotnet tool run RepoGen initial
```
### Key Configuration Options:
- **DBContextName**: The base name for your DBContext. The tool will automatically append "DBContext" to it.
- **ConnectionString**: A valid connection string to your database.
- **Namespace**: The application namespace used in the generated code.
- **FoldersStructureModel**: Choose between different folder structure models (e.g., `MODEL_1` for default, `MODEL_2` for layered, `MODEL_3` for hexagonal or [`MODEL_CUSTOM`](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Step-by-step-practice-sample-with-MODEL_CUSTOM-guide) for user-defined model). See: [Folder Structure Models](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Folder-Structure)
- **LoggerCode**: Controls logger generation for Command (Individual CLI operations) & Batch (JSON-scripted multi-step executions).
- **Suffixes**: Controls Suffixes for model and entity classes.

> 💡 **Important:** The tool automatically appends `DBContext`, `Repository`, and `Service` to the relevant names, so you don’t need to include those suffixes in your configuration.

```json

//================================================================================
// Notes:
// - The word "DBContext" will be dynamically appended to the DBContextName.
// - The word "Repository" will be dynamically appended to the Repository Name.
// - The word "Service" will be dynamically appended to the Service Name.
//================================================================================

{
  "Config": {
    "DBConfig": {
      "SchemaID": "1", // OPTIONAL: Database schema ID (if not applicable leave it with 1)
      "DBContextName": "YOUR_DBCONTEXTNAME_HERE", // REQUIRED: Base name for DbContext (suffix "DBContext" will be added automatically)
       "ConnectionString": "Server=SERVER_NAME;Database=DATABASE_NAME;User Id=USER_NAME;Password=PASSWORD;TrustServerCertificate=True"
      // REQUIRED: Valid connection string to your database
    },
    "AppConfig": {
      "Namespace": "YOUR_NAMESPACE_HERE", // REQUIRED: Base namespace for generated code
      "FoldersStructureModel": "MODEL_1", // REQUIRED: Folder structure
      //   MODEL_1 (Default)
      //   MODEL_2 (Layered)
      //   MODEL_3 (Hexagonal/Ports & Adapters)
      //   - MODEL_CUSTOM (Define your own folder structure to fit your specific project architecture)
      "LoggerCode": "101", // REQUIRED: Logger file generation control
      //   100: No logger
      //   101: Logger for Command (Individual CLI operations) & Batch (JSON-scripted multi-step executions)
      //   102: Logger for Command only
      //   103: Logger for Batch only
      "Suffixes": {
        "Model": "Entity", // Suffix for domain or entity classes
        "DTO": "Request" // Suffix for data transfer objects 
 
      }
    }
  }
}

```

#### 📌 Supported LoggerCode values:

- `100`: No logger
- `101`: Logger for both Command & Batch
- `102`: Command only
- `103`: Batch only
