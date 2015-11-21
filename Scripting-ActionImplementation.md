# Scripting ActionImplementation

An important object for scrpting is the owner of the script that is of type 'ActionImplementation'. The ActionImplementation contains properties and methods for database connection, table names and support methods. The most important ones will be listed here.

- public Database.DBCon DatabaseConnection { get; private set; }
- public string AssignedTableName { get; private set; }
- public string ActionInputTableName { get; }
- public void CreateTableInDatabase(string tableName, bool dropIfExists = false, bool emptyIfExists = true)
- public string ConnectorOutputTableName(Operator op)
- public void SelectGeocachesOnWhereClause(string inputTableName, string targetTableName, string whereClause, string innerJoins = "")
- public void InsertGeocacheCodes(string targetTableName, List<string> codes)

The use of these properties and methods will be explained in the examples.
