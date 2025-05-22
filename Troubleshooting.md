
## 🐞 Troubleshooting & Error Handling
 
This section covers common issues users might encounter while using the tool, along with potential causes and resolutions.
### ❌ Error: The option 'XXX' is not valid
**Cause:** This error typically occurs when an invalid option is passed to the CLI tool, or the command is not recognized.
**Solution:** 
- Make sure you are using the Write option.
- Usage: dotnet tool run RepoGen help or See [Usage Guide](https://github.com/AminaElsheikh/DEFC.Util.RepoGen?tab=readme-ov-file#-usage-guide) section.
### ❌ Error: Invalid command. Please provide valid arguments.
**Cause:** This error typically occurs when an invalid command is passed to the CLI tool, or the command is not recognized.
**Solution:**
- Make sure you are using the Write command.
- Usage: dotnet tool run RepoGen help or See [Usage Guide](https://github.com/AminaElsheikh/DEFC.Util.RepoGen?tab=readme-ov-file#-usage-guide) section.

### ❌ Error: A network-related or instance-specific error occurred while establishing a connection to SQL Server. The server was not found or was not accessible. Verify that the instance name is correct and that SQL Server is configured to allow remote connections. (provider: Named Pipes Provider, error: 40 - Could not open a connection to SQL Server)
**Cause:**

- This error typically indicates one of the following:
- The SQL Server instance is not running or accessible.
- Incorrect server name or instance name in the connection string.
- The SQL Server instance is not configured to allow remote connections.
- Network issues or firewall restrictions preventing the connection.
**Solution:**

**1- Check SQL Server instance status:**
- Ensure the SQL Server instance is running. You can check the SQL Server instance status through **SQL Server Configuration Manager** or **Services in Windows**.
**2- Verify the connection string:**
- Double-check that the connection string in `RepoGen.json` is correct. Ensure the **server name**, **instance name**, and **authentication credentials** are valid.
**3- Check SQL Server configuration:**
- Ensure the SQL Server instance is configured to allow remote connections.
**4- Check firewall settings:**
- Ensure there are no **firewall** rules blocking SQL Server connections:
**5- Test with SQL Server Management Studio (SSMS):**
- Try connecting to the database manually using SSMS with the same credentials and connection string.
- If it works in SSMS but not via the tool, there might be issues with how the connection string is configured or passed to the tool.
**6- Check Named Pipes and TCP/IP settings:**
- If the error mentions the **Named Pipes provider**, you may need to configure SQL Server to accept TCP/IP connections instead of Named Pipes:
- Open **SQL Server Configuration Manager**, then ensure **TCP/IP** is enabled and configured correctly.
**7- Test network connectivity:**
- Use **ping** or **telnet** to test network connectivity between the application and the SQL Server.
 