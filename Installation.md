# 🛠️ Installation

Follow these steps to install and set up **DEFC.Util.RepoGen** for your project.

## Requirements

- **.NET 6** or higher
- **SQL Server** (or a compatible database)
- Command-line interface (CLI) access to run `.NET` commands

---

## Installing RepoGen Tool

1. **Install via NuGet CLI**

   Run the following command to install the tool globally:
   ```bash
   dotnet tool install -g RepoGen
2. **Installing in a specific project** (optional)
If you wish to install RepoGen for a specific project, run the following:
```bash
dotnet tool install RepoGen --local
```
## Configuring RepoGen
After installation, configure **RepoGen** to work with your SQL Server stored procedures.
**1. Create a Configuration File**
Create a `RepoGen.config.json` file in the root directory of your project.
Example configuration:
```json
{
    "ConnectionString": "Server=your-server;Database=your-database;User Id=your-user;Password=your-password;",
    "DefaultFolderStructure": "default"
}
```
**2. Verify Connection**

Ensure that the connection string is correct and can successfully connect to your SQL Server.

---

## Running RepoGen

After installation and configuration, you can run RepoGen to generate repositories and map stored procedures.

**1. Map a Stored Procedure to a Repository**
Use the following command to generate a repository:
```bash
dotnet tool run RepoGen map --sp sp_YourStoredProcedure --repo YourRepository
```
This will create a repository that is automatically mapped to the 'sp_YourStoredProcedure' stored procedure in the 'YourRepository' folder.
**2. Generate for Multiple Stored Procedures**
To map multiple stored procedures, run:
```bash
dotnet tool run RepoGen map --sp sp_Proc1 --sp sp_Proc2 --repo YourRepository
```
## Troubleshooting
If you encounter any issues, make sure:
- Your connection string is valid and the SQL Server is accessible.
- The stored procedures you want to map exist in the database.
For additional support, please check the [FAQ.md](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/blob/main/FAQ.md) or contact the project maintainers.








