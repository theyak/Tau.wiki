The TauDb module serves as a basic DBAL (Database Abstract Layer). I must say it is quite basic at the moment. If we are lucky it will be improved upon in the future.

# Example

```php5
$server = new TauDbServer('database-name', 'username', 'password');
$db = TauDB::init('mysql', $server);
```

# Properties
<table>
    <thead>
        <tr>
            <th>Variable</th>
            <th>Description</th>
            <th>Default</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>$extendedDebug</td>
            <td>Show additional error info on error.</td>
            <td>false</td>
        </tr>
    </tbody>
</table>

# Static Methods

**::init($engine, TauDbServer $server)**

Parameters:
<table>
    <tr>
        <td>$engine</td>
        <td>The database engine to you. Currently only supports mysql :(</td>
    </tr>
    <tr>
        <td>$server</td>
        <td>
            An instance of TauDbServer which provides information about the database
            conntection and database to use.
        </td>
    </tr>
</table>


# Methods

**setCache(TauCache $cache)**

Set the cache to use for SELECT queries.

# TODOs

Finish these docs!
