The TauDb module serves as a basic DBAL (Database Abstract Layer). I must say it is quite basic at the moment. 

As of version 1.1, the DBAL supports method chaining for SELECT queries. See end of document for method chaining methods and examples.

# Example

```php
$server = new TauDbServer('database-name', 'username', 'password');
$db = TauDB::init('mysqli', $server);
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
        <td>The database engine to you. Currently only supports mysqli :(</td>
    </tr>
    <tr>
        <td>$server</td>
        <td>
            An instance of TauDbServer which provides information about the database
            connection and database to use.
        </td>
    </tr>
</table>

Return:
TauDb Object, or more accurately, an object that inherits TauDb.


# Formatting methods to construct queries

### escape($value)

An magical function that escapes PHP types to SQL types.
You can pass all sorts of crazy things in to this, null, a `DateTime` value, a [[TauSqlExpression]], a string, a float, an
integer, or a boolean. If none of the above are passed in, then it will
just return the database's empty value.

#### Example 1:
```php
$two_hours_ago = new DateTime("-2 hours");
echo "SELECT * FROM `users` WHERE `created_at` > ' . $db->escape($two_hours_ago);
````

#### Output:
```sql
SELECT * FROM `users` WHERE `created_at` > '2022-07-10 12:29:53'
```

#### Example 2:
```php
$input = $_GET['username']; // Joey
echo "SELECT * FROM `users` WHERE `username` = ' . $db->escape($username);
```

#### Output:
```sql
SELECT * FROM `users` WHERE `username` = 'Joey'
```

#### Example 3:
```php
$input = $_GET['username']; // I'm\a "leet" hax0r
echo "SELECT * FROM `users` WHERE `username` = ' . $db->escape($username);
```

#### Output:
```sql
SELECT * FROM `users` WHERE `username` = 'I\'m\\a \"leet\" hax0r`'
```

<hr>

### stringify($string, $quote = true)

Encode a string into a string suitable for use in a SQL statement,
including proper escaping and quotations around value.

Parameters:
| Parameter | Description |
| ----- | --- |
| string&nbsp;$string | String to prepare for use in SQL statement |
| bool $quote | Specifies whether or not to wrap the string in quotes. You usually want this true unless escaping field names or other SQL code. Defaults to true. |

#### Example:
```php
$db = TauDb::init('mysqli', new TauDbServer);
echo "SELECT * FROM sometable WHERE name = " . $db->stringify('quotes"in\'this;string');
```

#### Output: 
```sql
SELECT * FROM sometable WHERE name = 'quotes\"in\'this;string'
````

<hr>

### raw($string)
Return a TauSqlExpression object, which is passed into the query as is, with no escaping. Use only when you really know what you want to put in the query. Most often used when incrementing or decrementing a field value.

Parameters:
| Parameter | Description |
| ----- | --- |
| string $string | The SQL expression to use |


#### Example:
```php
$update = ['counter' => $db->raw('`counter` + 1')];
$where = ['user_id' => 4];
$db->update('user_logins', $update, $where);
```

#### Runs the query:
```sql
UPDATE `user_logins`
SET `counter` = `counter` + 1
WHERE `user_id` = 4
```

<hr>

### datetime($time)

Converts any string compatible with strtotime() to a representation used by the database. For MySQL this is YYYY-MM-DD HH:MM:SS.

Parameters:
| Parameter | Description |
| ----- | --- |
| string $time | The string which can be converted by strtotime to convert. (Default: "now") |

#### Example:
```php
echo 'SELECT * FROM `users` WHERE `created_at` > ' . $db->datetime('yesterday');
```

#### Output:
```sql
-- Date will differ depending on the day run
SELECT * FROM `users` WHERE `created_at` > "2022-04-12 00:00:00"
```

<hr>

### in($field, $set)

Cretes an `IN ()` SQL expression, generally for use within the `WHERE` clause.

#### Parameters:
| Parameter | Description |
| ----- | --- |
| string $field | Name of field to search data |
| array $data | Array of values to include in search |

#### Example:
```php
echo 'SELECT * FROM `users` WHERE ' . $db->in('user_id', [5, 6, 19]);
```

### Output:
```sql
SELECT * FROM `users` WHERE `user_id` IN (5, 6, 19)
```

<hr>

### notIn($field, $set)

Cretes an `NOT IN ()` SQL expression, generally for use within the `WHERE` clause.

#### Parameters:
| Parameter | Description |
| ----- | --- |
| string $field | Name of field to search data |
| array $data | Array of values exclude in search |

#### Example:
```php
echo 'SELECT * FROM `users` WHERE ' . $db->notIn('user_id', [5, 6, 19]);
```

### Output:
```sql
SELECT * FROM `users` WHERE `user_id` NOT IN (5, 6, 19)
```

<hr>

**inSet($field, $set, $negate)**<br>

> Deprecated, use `in()` and `notIn()` instead.

Create an IN SET SQL expression, generally for use within in the WHERE clause.

Parameters:
<table>
    <tr>
        <td>$field</td>
        <td>Name of field in which to search data</td>
    </tr>
    <tr>
        <td>$data</td>
        <td>
            Array of values to be allowed
        </td>
    </tr>
    <tr>
        <td>$negate</td>
        <td>
           Boolean flag indicating if the result should be negated,
           i.e., NOT IN set. Defaults to false. (NOTE: Using in($field, $set) and notIn($field, $set) is equivalent to passing in false and true to inSet, respectively.)
        </td>
    </tr>
</table>

Example:
```php
$db = TauDb::init('mysqli', new TauDbServer);
echo "SELECT * FROM users WHERE " . $db->inSet('id', array(1, 2, 3)) . '<br>';
echo "SELECT * FROM users WHERE " . $db->inSet('id', array(1, 2, 3), true);
```

``SELECT * FROM users WHERE `id` IN (1, 2, 3)``<br>
``SELECT * FROM users WHERE `id` NOT IN (1, 2, 3)``

<br>
<br>
<br>

## Query Data

**fetchOne($sql, $expires = 0)**

Retrieve exactly one record from a SQL SELECT statement.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
An assocaitive array of the record retrieved.

<br>
<br>
<br>

**fetchOneObject($sql, $expires = 0)**

Retrieve exactly one record from a SQL SELECT statement.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
An object representation of the	record retrieved.

<br>
<br>
<br>

**fetchAll($sql, $expires = 0)**

Retrieve all records from a SQL SELECT statement.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
An array of associative array of the records retrieved.

<br>
<br>
<br>

**fetchAllObject($sql, $expires = 0)**

Retrieve all rows, each row as an object, from an SQL query

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
An array of records retrieved, each record as an object.

<br>
<br>
<br>

**fetchAllWithId($sql, $id = '', $expires = 0)**

Retrieve all rows from an SQL query indexed by ID.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$id</td>
        <td>string</td>
        <td>
	    Name of field to use as an ID and subsequently the key of
	    the returned associative array. If left blank,
	    the first field is used.
	</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
An associative array of associative array of the records retrieved.

<br>
<br>
<br>

**fetchPairs($sql, $expires = 0)**

Fetch pairs from the database. First value in result set is used as
array key and second value in result set is set as value.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
An associative array of data.

<br>
<br>
<br>

**fetchColumn($sql, $expires = 0)**

Fetch a column of values from the database.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
A numerically indexed array of data.

<br>
<br>
<br>

**fetchValue($sql, $expires = 0)**

Fetch a single value from the database. Very useful for thinks like
SELECT COUNT(*) FROM ... WHERE ...

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
A value from the database

<br>
<br>
<br>

## Modify Data

**insert($table, $data)**

Inserts data in to a table

Parameters:
<table>
    <tr>
        <td>$table</td>
        <td>string</td>
        <td>Name of table to insert data</td>
    </tr>
    <tr>
        <td>$data</td>
        <td>
            Associative Array
        </td>
        <td>
            Field names and data values to insert
            in to the database table
        </td>
    </tr>
</table>
Example:

```php
$db = TauDb::init('mysqli', new TauDbServer);
$db->insert('users', [
    'name' => 'Fred Flinstone',
    'email' => 'fred@bedrock.com',
]);
```

<br>
<br>
<br>

**update($table, $data, $where)**

Parameters:
<table>
    <tr>
        <td>$table</td>
        <td>string</td>
        <td>Name of table to update data</td>
    </tr>
    <tr>
        <td>$data</td>
        <td>
            Associative Array
        </td>
        <td>
            Field names and data values to update
            in to the database table
        </td>
    </tr>
    <tr>
        <td>$where</td>
        <td>string|array</td>
        <td>
	    The "WHERE" clause to filter what rows are updated. May be a string
	    or associative array of field name/value pairs. If an array, they
	    are ANDed together.
	</td>
    </tr>
</table>
Example:

```php
$db->update('users', [
    'name' => 'Fred Flinstone',
    'email' => 'fred@bedrock.com',
    'counter' => $db->raw('`counter` + 1'),
], ['id' => 123]);
```
<br>
<br>
<br>

**upsert($table, $insert, $update = null)**

Inserts data or updates data if a unique key already exists.

Parameters:
<table>
    <tr>
        <td>$table</td>
        <td>string</td>
        <td>Name of table to insert or update data</td>
    </tr>
    <tr>
        <td>$insert</td>
        <td>
            Associative Array
        </td>
        <td>
            Data to be inserted if record does not currently exist
        </td>
    </tr>
    <tr>
        <td>$update</td>
        <td>Associative Array</td>
        <td>
            Data to update if record already exists. If not provided,
            the data in $insert is used.
    	</td>
    </tr>
</table>
Example:

```php
// Insert Fred for his new job at Spacley Sprockets based on the unique
// key _email_. If the email does not exist, a new row is inserted into
// the database. If the row does exist, it will be overwritten with
// the specified data. In this case, it updates name to Fred Flinstone.
$db = TauDb::init('mysqli', new TauDbServer);
$db->upsert('users', [
    'name' => 'Fred Flinstone',
    'email' => 'fred@spacelysprocekts.com',
]);
```
<br>
<br>
<br>



**insertUpdate($table, $data, $where)**

Performs a SELECT on data to see if it exists. If not found, then a new
row is inserted. If found, then the row is updated. This is subject
to race conditions. Upsert() should be used if at all possible.

Parameters:
<table>
    <tr>
        <td>$table</td>
        <td>string</td>
        <td>Name of table to update data</td>
    </tr>
    <tr>
        <td>$data</td>
        <td>
            Associative Array
        </td>
        <td>
            Field names and data values to update
            in to the database table
        </td>
    </tr>
    <tr>
        <td>$where</td>
        <td>string|array</td>
        <td>
	    The "WHERE" clause to filter what rows are updated. May be a string
	    or associative array of field name/value pairs. If an array, they
	    are ANDed together.
	</td>
    </tr>
</table>
Example:

```php
// Fred has a new job at Spacley Sprockets. Add Fred to the
// database or replace a current row with email fred@bedrock.com
$db = TauDb::init('mysqli', new TauDbServer);
$db->insertUpdate('users', [
    'name' => 'Fred Flinstone',
    'email' => 'fred@spacelysprockes.com',
], ['email' => 'fred@bedrock.com']);
```

<br>
<br>
<br>

**whereSql($where, $includeKeyword = true)**

Create a WHERE string for SQL statement. If an array is passed in, the WHERE
is constructed based on the key and value pairs of the array and ANDed together.
If a string is passed in, it is just returned, possibly with WHERE prepended
if needed.

Parameters:
<table>
    <tr>
        <td>$where</td>
        <td>string|array</td>
        <td>
	    The "WHERE" clause to filter what rows are updated. May be a string
	    or associative array of field name/value pairs. If an array, they
	    are ANDed together.
	</td>
    </tr>
    <tr>
	<td>$includeKeyword</td>
	<td>boolean</td>
	<td>
	    Flag indicating if the keyword "WHERE" should be included in result.
	    Defaults to true
	</td>
    </tr>
</table>

Examples:
```
// The following are all equivalent
$db->whereSql('where id = 1 AND class = 4');
$db->whereSql('id = 1 AND class = 4');
$db->whereSql(array('id' => 1, 'class' => 4));
```

<br>
<br>
<br>



**limitSql($start, $limit = null)**

Create a LIMIT string for SQL.

Parameters:
<table>
    <tr>
        <td>$start</td>
        <td>int</td>
        <td>
            The row number to start retrieval at, or, if $limit === null,
            the number of rows to retrieve.
	</td>
    </tr>
    <tr>
	<td>$limit</td>
	<td>int</td>
	<td>
	    Number of rows to retrieve. If null, $start will be used to
	    determine number of rows to retrieve starting with first $row
	</td>
    </tr>
</table>

Examples:
```
// SQL query for retrieving first 10 rows
echo $db->limitSql(10);
>>> LIMIT 10

// Same as above
echo $db->limitSql(0, 10);
>>> LIMIT 10

// SQL query for retrieving 10 rows starting from row 5
echo $db->limiSql(5, 10);
>>> LIMIT 5, 10
```

<br>
<br>
<br>



**select($sql, $expires = 0)**

Perform a SELECT, or read, query to the database. This method should always
be used for read queries, espeically in master/slave setups.

You probably won't use this much, instead using one of the
**fetchX()** methods as document below.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache
        </td>
    </tr>
</table>

Returns:<br>
A result set handle to be used with **fetch()**.

<br>
<br>
<br>

**query($sql, $expires = 0)**

Perform a write query, such as INSERT or UPDATE to the database. You
can pass a SELECT statement in, but it will simply call the **select** method.

You probably won't use this a whole lot, and instead use **update()** and
**insert()**.

Parameters:
<table>
    <tr>
        <td>$sql</td>
        <td>string</td>
        <td>SQL query. Should only be a read query such as SELECT</td>
    </tr>
    <tr>
        <td>$expires</td>
        <td>int</td>
        <td>
            Time, in seconds, to keep data in cache. Only valid if query is SELECT.
        </td>
    </tr>
</table>

<br>
<br>
<br>

**fetch($resultSet = null)**

Fetch a row from the datbase based on a result set obtained from **select()**.

Parameter:
<table>
    <tr>
        <td>$resultSet</td>
        <td>Result Set</td>
        <td>
		Result set obtained from a **select
		()** call. If empty,
		the last result set is used.
	</td>
    </tr>
</table>

<br>
<br>
<br>

**freeResult($resultSet)**

Release result set, obtained from **select()** from memory.
Parameter:
<table>
    <tr>
        <td>$resultSet</td>
        <td>Result Set</td>
        <td>
		Result set obtained from a **select
		()** call. If empty,
		the last result set is used.
	</td>
    </tr>
</table>

<br>
<br>
<br>

## Other Methods

**setCache(TauCache $cache)**

Set the cache to use for SELECT queries.

<br><br><br>

**isTable($table, $dbName = null)**

Check if table exists in database.

Parameters:
<table>
    <tr>
        <td>$table</td>
        <td>string</td>
        <td>
        	Name of table
		</td>
	</tr>
	<tr>
        <td>$dbName</td>
	<td>string</td>
	<td>
	    Name of database from which to check if table exists. If
	    empty, the currently active database is used.
	</td>
    </tr>
</table>

Example:
```
var_dump($db->isTable('tablename'));
```

<br>
<br>
<br>

**isField($field, $table, $dbName = null)**

Check if field exists in a table.

Parameters:
<table>
    <tr>
        <td>$field</td>
        <td>string</td>
        <td>
            Name of field
        </td>
    </tr>
    <tr>
        <td>$table</td>
        <td>string</td>
        <td>
        	Name of table
		</td>
	</tr>
	<tr>
        <td>$dbName</td>
		<td>string</td>
		<td>
		    Name of database from which to check if table exists. If
		    empty, the currently active database is used.
		</td>
    </tr>
</table>

Example:
```
var_dump($db->isField('fieldname', 'tablename'));
```

<br>
<br>
<br>

**setWriteDatabase($db)**

For use in master/slave configuration, set's the database to write to
in calls to **insert()**, **update()**, and **query()**.

Parameters:
<table>
    <tr>
        <td>$db</td>
        <td>TauDb instance</td>
    </tr>
</table>

Example:
```
$db = TauDb::init('mysqli', new TauDbServer);
$writeServer = new TauDbServer($dbName, $dbUser, $dbPass, $writeHost, $writePort);
$writeDb = TauDb::init('mysqli', $writeServer);
$db->setWriteDatabase($writeDb);
```

<br>
<br>
<br>

**insertId()**

Retrieve ID from last database INSERT operation

<br>
<br>
<br>

**affectedRows()**

Retrieve number of rows affected from last database INSERT or UPDATE operation.

<br>
<br>
<br>

**nullValue()**

Return:<br>
SQL Null value

<br>
<br>
<br>

**emptyValue()**

Return:<br>
SQL empty value


Example:
```
$db = TauDb::init('mysqli', new TauDbServer);
echo "The empty value in MySQL is: " . $db->emptyValue();
```

`The empty value in MySql is: ''`

<br>
<br>
<br>

**fieldName($fieldName)**

Retrieve a field name in SQL format

Example:
```
$db = TauDb::init('mysqli', new TauDbServer);
echo $db->fieldName('u.name');
```

`` `u`.`name` ``

<br>
<br>
<br>

**insertSql($table, $data)**

Primarily a helper function for ***insert()***, create an INSERT SQL statement.

Parameters:
<table>
    <tr>
        <td>$table</td>
        <td>Name of table to insert data</td>
    </tr>
    <tr>
        <td>$data</td>
        <td>
            Associative array of field names and data values to insert
            in to the database table
        </td>
    </tr>
</table>

Return:
The SQL INSERT statement

Example:
```
$db = TauDb::init('mysqli', new TauDbServer);
echo $db->insertSql('users', array(
	'name' => 'Fred Flinstone',
	'email' => 'fred@bedrock.com',
));
```

`` INSERT INTO `users` (`name`, `email`) VALUES ('Fred Flinstone', 'fred@bedrock.com') ``

<br>
<br>
<br>

**updateSql($table, $data, $where)**

Primarily a helper function for **update()**, create an UPDATE SQL statement.

Parameters:
<table>
    <tr>
        <td>$table</td>
        <td>Name of table to update data</td>
    </tr>
    <tr>
        <td>$data</td>
        <td>
            Associative array of field names and data values to update
            in to the database table
        </td>
    </tr>
    <tr>
        <td>$where</td>
        <td>
		    The "WHERE" clause to filter what rows are updated. May be a string
		    or associative array of field name/value pairs. If an array, they
		    are ANDed together.
		</td>
    </tr>
</table>

Example:
```
$db = TauDb::init('mysqli', new TauDbServer);
echo $db->updateSql('users', [
    'name' => 'Fred Flinstone',
    'email' => 'fred@bedrock.com',
    'counter' => $db->raw('counter + 1'),
], ['id' => 123]);
```

`` UPDATE `users` SET `name` = 'Fred Flinstone', `email` = 'fred@bedrock.com', `counter` = counter + 1 WHERE `id` = 123 ``

<br>
<br>
<br>

# SELECT Method Chaining
As of version 1.1, a rudimentary system of method chaining is available. 

You should not use this, or any similar libraries, if performance is critical. Developing
your own SQL string will always run a lot faster than constructing with method chaining.

### Methods
**fields($fields)**

   List of fields to user for SELECT query

**from($table)**

    Table to use for SELECT query

**where($field, $value)**

    Where option for SELECT query

**or_where($field, $value)**

    OR where option for SELECT query

**limit($limit, $start)**

    Limit values for SELECT query

**sql($table = '', $limit = 0, $start = 0)**

    Builds the SQL statement for the SELECT builder

### Examples
Retrieve SQL string to select 4 rows from config table starting from row 20:

    echo $db->sql('config', 4, 20);
    >>> SELECT * FROM config LIMIT 20, 4

Retrieve row from table. 

    // Equivalent, but much more CPU and memory work, to:
    // $db->fetchOne("SELECT name FROM config WHERE (`key` = 'piggy') OR (`key` = 'horsie')");
    $row = $db
       ->from('config')
       ->fields('name')
       ->where('key', 'piggy')
       ->or_where('key', 'horsie')
       ->fetchOne();


# TODOs


# See Also
* [[TauSqlExpression]]
* [[TauCache]]
* [[TauDbServer]]