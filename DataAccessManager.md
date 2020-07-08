The DataAccessManager allows executing SQL on a database and is a wrapper around commonly found database adapters (currently MSSQL/MySQL).

***

## API

### Constructor - DataAccessManager(string connectionstring, DatabaseAdapter databaseAdapterToUse)
_Class must be initialized this way for setting up connection string and which database adapter to use for running commands_

### **CanEstablishConnection**
_Returns an awaitable Task<bool> whether the database can be contacted and the provided connection string is correct_

### **BackupDatabase**
_Creates a backup of the database given in the connection string at specified backup location and returns an awaitable Task<SqlCommandExecutionResult> which contains information about the success and error messages_
* **string** backupPath - the location where the backup file will be created

### **GetDatabaseName** (static)
_Returns the name of the database from a valid connection string_
* **string** connectionString - a valid connection string

### **ExecuteSqlCommands**
_Executes the given commands on the database given by the provided information from the connection string and the chosen database adapter_
* **string** commands - SQL commands to run (should be valid, won't be checked before getting executed)

