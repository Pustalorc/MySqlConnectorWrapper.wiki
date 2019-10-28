First of all, either get a copy of the library from the [releases](https://github.com/Pustalorc/MySqlConnectorWrapper/releases) or use [this other wiki page](https://github.com/Pustalorc/MySqlConnectorWrapper/wiki/Import) to import it into your repository.


Once you have the library on your project and referenced, you will start using it, and here's where the fun begins.


First things first, you need a configuration for the connector to use, or it won't know what MySql server to connect to, nor which database to use.

For this, you want to create a class and have it inherit the Interface `IConnectorConfiguration`.

Here's an example:

```C#
public class DatabaseConfig : IConnectorConfiguration
{
    public string DatabaseAddress { get; set; } = "localhost";
    public ushort DatabasePort { get; set; } = 3306;
    public string DatabaseUsername { get; set; } = "root";
    public string DatabasePassword { get; set; } = "password";
    public string DatabaseName { get; set; } = "database";
    public bool UseCache { get; set; } = true;
    public ulong CacheRefreshIntervalMilliseconds { get; set; } = 1250;

    public DatabaseConfig()
    {
    }
}
```
(Note: The properties can have `set;` added if you wish to be able to modify them and use them as real configuration in terms of it being in a configuration file, otherwise, setting the defaults and leaving it with `get;` only will be fine.)

You can also find another example configuration [here](https://github.com/Pustalorc/MySqlConnectorWrapper/blob/master/MySqlConnectorWrapper/Configuration/DefaultConnectorConfiguration.cs).


Once you have a default configuration and you think you are ready to move on, you can then start creating your own `Database` class.

This class will serve as another layer of wrapping, one that will check data against anything stored, or simply just request query executions.

```C#
public class Database : ConnectorWrapper<DatabaseConfig>
{
    public Database(DatabaseConfig config) : base(config)
    {
    }
}
```

It should be noted that since the wrapper doesn't know what tables should be in the database, in your `Database` class you will need a `Schema()` function in order to check and create the necessary tables with the correct structure.

Here's an example on how that should look like and work:

```C#
public class Database : ConnectorWrapper<DatabaseConfig>
{
    public Database(DatabaseConfig config) : base(config)
    {
        Schema();
    }

    private void Schema()
    {
        var output = ExecuteQuery(new Query("SHOW TABLES LIKE 'Table';", EQueryType.Scalar));
        if (output.Output != null) return;

        ExecuteQuery(new Query("CREATE TABLE `Table` (`Id` INT NOT NULL, PRIMARY KEY (`Id`));", EQueryType.NonQuery));
    }
}
```

Once you have the `Database` and a `Schema()`, all that's left to do is for you to write as many methods as you need to use to add data, retrieve data or similar.

Each one of those methods should call `RequestQueryExecute()` as to avoid any conflicts with multiple queries running at the same time.

Note that if any query needs to be cached or its result is needed, the `Callback` that is part of the `Query` class has to be utilised, or a `SELECT * FROM` query has to be executed at the start of the program and cached.

```C#
public class Database : ConnectorWrapper<DatabaseConfig>
{
    public List<int> Rows;

    public Database(DatabaseConfig config) : base(config)
    {
        Schema();

        ExecuteQuery(new Query("SELECT * FROM `Table`;", EQueryType.Reader, FillRows, true));
    }

    private void Schema()
    {
        var output = ExecuteQuery(new Query("SHOW TABLES LIKE 'Table';", EQueryType.Scalar));
        if (output.Output != null) return;
	
        ExecuteQuery(new Query("CREATE TABLE `Table` (`Id` INT NOT NULL, PRIMARY KEY (`Id`));", EQueryType.NonQuery));
    }

    private void FillRows(QueryOutput output)
    {
        var newRows = new List<int>();
        if (output.Query.QueryType != EQueryType.Reader) return;

        var outputReader = (List<Row>) output.Output;
        foreach (var row in outputReader)
        {
            var id = row["Id"].ToString();
            if (!int.TryParse(id, out var rowId)) rowId = -1;
            newRows.Add(rowId);
        }

        Rows = newRows;
    }

    public void AddNewRow()
    {
        RequestQueryExecute(false, new Query("INSERT INTO `Table` (`Id`) VALUES(0);", EQueryType.NonQuery));
    }

    public int GetRow()
    {
        RequestQueryExecute(false, new Query("SELECT * FROM `Table`;", EQueryType.Scalar, output => return output.Output))
    }
}
```

Finally, if your query uses `MySqlParameter`s, you can insert them with the query and they'll automatically be added before execution.

For example:

```C#
RequestQueryExecute(false, new Query("INSERT INTO `Table` (`Id`) VALUES(@id);", EQueryType.NonQuery, queryParameters: new MySqlParameter("@id", 0)));
```

You may be asking what `RequestQueryExecute()`'s first argument is, well it is meant to determine if all of the passed queries within that single method call should be executed all at the same time (within the same transaction).