### ✅ RepoGen Command Summary
|**Feature**| **Command** |**Sample Usage** |**Shorthand Usage**|
|-------------|-------------|------------------|------------------|
| Initialization| `initial` |`dotnet tool run RepoGen initial` | __ |
| Re-init (force)| `initial --force` |`dotnet tool run RepoGen initial --force` |`dotnet tool run RepoGen initial -f`|
|Structure Setup| `structure set` | `dotnet tool run RepoGen structure set` |  __ |
|Structure Test| `structure test` | `dotnet tool run RepoGen structure test` | __ |
|DB Connection Test| `test db-connection` | `dotnet tool run RepoGen test db-connection` | __ |

### 🏗️ Generation Commands
|**Feature**| **Command** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
|Add New Repo| `add --repo <RepoName>` | `dotnet tool run RepoGen add --repo Order` |`dotnet tool run RepoGen add -r Order`|
|Add UoW| `add --uow` | `dotnet tool run RepoGen add --uow` |`dotnet tool run RepoGen add -u`|
|Add Generic CRUD Repo| `add --crud` | `dotnet tool run RepoGen add --crud` | `dotnet tool run RepoGen add -c`|

### 🔁 Stored Procedure Mapping
|**Feature**| **Command** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
|Map SP to Repo| `map --sp <SPName> --repo <RepoName>` | `dotnet tool run RepoGen map --sp sp_InsertOrder --repo Order` |`dotnet tool run RepoGen map -sp sp_InsertOrder -r Order` |
|Map SP to Repo + Controller| `map --sp <SPName> --repo <RepoName> --controller <ControllerName> --endpoint <EndpointName> --<Method>` | `dotnet tool run RepoGen map --sp sp_InsertOrder --repo Order --controller Order --endpoint InsertOrder --post`|`dotnet tool run RepoGen map -sp sp_InsertOrder -r Order -c Order -ep InsertOrder -p` |
|Remap SP to Repo (overwrites the previous mapping)| `re-map --sp <SPName> --repo <RepoName>` | `dotnet tool run RepoGen re-map --sp sp_UpdateOrder --repo Order` |`dotnet tool run RepoGen re-map -sp sp_UpdateOrder -r Order` |
|Remap SP to Repo + Controller| `re-map --sp <SPName> --repo <RepoName> --controller <ControllerName> --endpoint <EndpointName> --<Method>` | `dotnet tool run RepoGen re-map --sp sp_InsertOrder --repo Order --controller Order --endpoint InsertOrder --post`|`dotnet tool run RepoGen re-map -sp sp_InsertOrder -r Order -c Order -ep InsertOrder -p` |
|Remove SP from Repo| `remove --sp <SPName> --repo <RepoName>` | `dotnet tool run RepoGen remove --sp sp_DeleteOrder --repo Order` | `dotnet tool run RepoGen remove -sp sp_DeleteOrder -r Order` |

### 🧬 CRUD Generation
|**Feature** | **Command** | **Sample Usage** |**Shorthand Usage**|
|-------------|------------------|------------------|------------------|
|CRUD + Service| `crud --tbl <TableName> --service <ServiceName>` | `dotnet tool run RepoGen crud --tbl Orders --service Order` | `dotnet tool run RepoGen crud -t Orders -s Order` |
|Force CRUD + Service| `crud --tbl <TableName> --service <ServiceName> --force` |  `dotnet tool run RepoGen crud --tbl Orders --service Order --force` | `dotnet tool run RepoGen crud -t Orders -s Order -f` |
|CRUD Service + Controller| `crud --tbl <TableName> --service <ServiceName> --controller <ControllerName>` | `dotnet tool run RepoGen crud --tbl Orders --service Order --controller Orders` | `dotnet tool run RepoGen crud -t Orders -s Order -c Orders` |
|Force CRUD Service + Controller| `crud --tbl <TableName> --service <ServiceName> --controller <ControllerName> --force` | `dotnet tool run RepoGen crud --tbl Orders --service Order --controller Orders --force` | `dotnet tool run RepoGen crud -t Orders -s Order -c Orders -f` |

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
