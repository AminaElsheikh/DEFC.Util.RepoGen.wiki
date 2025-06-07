### ✅ RepoGen Command Summary
| **Command** | **Description** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
| `initial` | Creates the initial `RepoGen.json` config file. | `dotnet tool run RepoGen initial` |`dotnet tool run RepoGen initial`|
| `initial --force` or `initial -f` | Reinitializes RepoGen, overwriting existing setup. | `dotnet tool run RepoGen initial --force` |`dotnet tool run RepoGen initial -f`|
| `structure set` | Sets up the folder structure based on selected model in `RepoGen.json`. | `dotnet tool run RepoGen structure set` | `dotnet tool run RepoGen structure set`|
| `structure test` | Tests whether the selected folder structure is valid. | `dotnet tool run RepoGen structure test` |`dotnet tool run RepoGen structure test`|
| `test db-connection` | Tests the DB connection string from `RepoGen.json`. | `dotnet tool run RepoGen test db-connection` |`dotnet tool run RepoGen test db-connection`|

### 🏗️ Generation Commands
| **Command** | **Description** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
| `add --repo <RepoName>` | Adds a new repository interface and implementation. | `dotnet tool run RepoGen add --repo Order` |`dotnet tool run RepoGen add -r Order`|
| `add --uow` | Adds a Unit of Work class to coordinate repositories. | `dotnet tool run RepoGen add --uow` |`dotnet tool run RepoGen add -u`|
| `add --crud` | Adds a generic CRUD repository base. | `dotnet tool run RepoGen add --crud` | `dotnet tool run RepoGen add -c`|

### 🔁 Stored Procedure Mapping
| **Command** | **Description** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
| `map --sp <SPName> --repo <RepoName>` | Maps a stored procedure to a repository. | `dotnet tool run RepoGen map --sp sp_InsertOrder --repo Order` |`dotnet tool run RepoGen map --sp sp_InsertOrder -r Order` |
| `re-map --sp <SPName> --repo <RepoName>` | Remaps an SP (overwrites the previous mapping). | `dotnet tool run RepoGen re-map --sp sp_UpdateOrder --repo Order` |`dotnet tool run RepoGen re-map --sp sp_UpdateOrder -r Order` |
| `remove --sp <SPName> --repo <RepoName>` | Removes a stored procedure mapping from a repository. | `dotnet tool run RepoGen remove --sp sp_DeleteOrder --repo Order` | `dotnet tool run RepoGen remove --sp sp_DeleteOrder -r Order` |

### 🧬 CRUD Generation
| **Command** | **Description** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
| `crud --tbl <TableName> --service <ServiceName>` | Generates CRUD operations for a table. | `dotnet tool run RepoGen crud --tbl Orders --service Order` | `dotnet tool run RepoGen crud -t Orders -s Order` |
| `crud --tbl <TableName> --service <ServiceName> --force` | Regenerates CRUD code (overwriting existing). | `dotnet tool run RepoGen crud --tbl Orders --service Order --force` | `dotnet tool run RepoGen crud -t Orders -s Order -f` |

### 🔁 Reset Commands
| **Command** | **Description** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
| `reset --uow` | Resets the existing Unit of Work class. | `dotnet tool run RepoGen reset --uow` | `dotnet tool run RepoGen reset -u` |
| `reset --crud` | Resets the generic CRUD repository. | `dotnet tool run RepoGen reset --crud` |`dotnet tool run RepoGen reset -c` |

### 📄 Batch Operations
| **Command** | **Description** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
| `add --batch <BatchFileName>` | Adds a batch file sample (without extension). | `dotnet tool run RepoGen add --batch orders_batch` |`dotnet tool run RepoGen add -b orders_batch` |
| `batch --file <BatchFileName>` | Executes a batch of commands from a JSON file. | `dotnet tool run RepoGen batch --file orders_batch` |`dotnet tool run RepoGen batch -f orders_batch` |

### 🔍 Help & Version
| **Command** | **Description** | **Sample Usage** |
|-------------|------------------|------------------|
| `help` | Lists available commands and usage info. | `dotnet tool run RepoGen help` |
| `--version` | Shows the currently installed version of the tool. | `dotnet tool run RepoGen --version` |
