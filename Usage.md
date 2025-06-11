
## 🏁 Usage Guide
### 📁 1. Initialization
- Initialize the RepoGen tool
```bash
dotnet tool run RepoGen initial
```
- Force re-initialize the tool (overwrites existing files):
```bash
dotnet tool run RepoGen initial --force
``` 
### 🔧 2. Configuration
 Customize the 'RepoGen.json' file with your specific data and save the changes.  See [RepoGen.json – Tool Configuration](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Configuration)
### 🗂️ 3. Structure Setup
- Generate the repository pattern folder structure:
```bash
dotnet tool run RepoGen structure set
```
### 🧪 4. Testing 
- To confirm if the connection string in `RepoGen.json` is working:
```bash
dotnet tool run RepoGen test db-connection
```
- Test the structure model:
```bash
dotnet tool run RepoGen  structure test
```
### 🧱 5. Repository and Unit of Work Generation
- Add a Unit of Work class (if not already added):
```bash
dotnet tool run RepoGen add --uow
```
- Add a generic CRUD repository:
```bash
dotnet tool run RepoGen add --crud
```

- Add a new repository with unit of work (if not exists):
```bash
dotnet tool run RepoGen add --repo <YourRepoName>
```
### 🔁 6. Stored Procedure Mapping
- Map a stored procedure to a repository:
```bash
dotnet tool run RepoGen map --sp <YourStoredProcedureName> --repo <YourRepoName>
```
- Map a stored procedure to a repository with controller endpoint:
```bash
dotnet tool run RepoGen map --sp <YourStoredProcedureName> --repo <YourRepoName> --controller <ControllerName> --endpoint <EndpointName> --<Method>
```
- Remap a stored procedure to a repository:
```bash
dotnet tool run RepoGen re-map --sp <YourStoredProcedureName> --repo <YourRepoName>
```
- Remap a stored procedure to a repository with controller endpoint:
```bash
dotnet tool run RepoGen re-map --sp <YourStoredProcedureName> --repo <YourRepoName> --controller <ControllerName> --endpoint <EndpointName> --<Method>
```
- Remove a mapped stored procedure:
```bash
dotnet tool run RepoGen remove --sp <YourStoredProcedureName> --repo <YourRepoName>
```
### 🧬 7. CRUD
- Generate CRUD operations for a table:
```bash
dotnet tool run RepoGen crud --tbl <YourTableName> --service <YourServiceName>
```
- Generate CRUD operations for a table with endpoint generator:
```bash
dotnet tool run RepoGen crud --tbl <YourTableName> --service <YourServiceName> --controller <YourControllerName>
```
- Force regenerate CRUD operations for a table:
```bash
dotnet tool run RepoGen crud --tbl <YourTableName> --service <YourServiceName> --force
```
- Force regenerate CRUD operations for a table with endpoint generator:
```bash
dotnet tool run RepoGen crud --tbl <YourTableName> --service <YourServiceName>  --controller <YourControllerName> --force
```
### ♻️ 8. Reset

* Reset exists Unit of Work class:
```bash
dotnet tool run RepoGen reset --uow
```
* Reset exists generic CRUD repository:
```bash
dotnet tool run RepoGen reset --crud
```
### 📄 9. Batch Operations
- Add a batch file sample:
```bash
dotnet tool run RepoGen add --batch <YourBatchFileWithoutExtension>_WITHOUT_EXTENSION
```
- Run batch of commands from a JSON file:
```bash
dotnet tool run RepoGen batch --file <YourBatchFileWithoutExtension>
```

#### Batch File Sample
```json
{
  "Commands": [
    {
      "ID": "add-OrderItems-repo",
      "Command": "add --repo OrderItems"
    },
    {
      "ID": "map-insert-OrderItems",
      "Command": "map --sp sp_CreateOrderItem --repo OrderItems"
    },
    {
      "ID": "map-update-OrderItems",
      "Command": "map --sp sp_UpdateOrderItem --repo OrderItems"
    },
    {
      "ID": "map-delete-OrderItems",
      "Command": "map --sp sp_DeleteOrderItem --repo OrderItems"
    },
    {
      "ID": "map-get-OrderItems",
      "Command": "map --sp sp_GetOrderItemById --repo OrderItems"
    },
    {
      "ID": "map-get-all-OrderItems",
      "Command": "map --sp sp_GetAllOrderItems --repo OrderItems --controller OrderItems --endpoint --get"
    }

  ]
}
```
### ❓ Help
```bash
dotnet tool run RepoGen help
```
### 📦 Version
```bash
dotnet tool run RepoGen --version
```
