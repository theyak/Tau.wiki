### Introduction

The `TauDbQuery` class provides a minimal query builder for use with the `TauDb` class. As `TauDb` really only supports MyQSL databases, it is currently designed to work only with MySQL databases. (I don't think PostgreSQL would be hard to add to TauDb and TauDbQuery, try it and open a pull request!) 

Examples in this documentation assume that a `TauDbQuery` instance has already been created with

```php
$qb = new TauDbQuery();
```

and thus will be shown with the `$qb` variable.

### Tables and Columns

#### table(string $tableName): TauDbQuery

Specify the table name to use in query.

```php
$qb->table("table_name");
```

[PHP 8.0+] If you use casting to place your retrieved results in a class, you can specify the table name with the `dbtable` class attribute:

```php
#[dbtable('users')]
class Users
{
    public string $uuid;
    public string $username;
    public string $email
}
```

#### select(string ...$columns): TauDbQuery

Specify the columns to retrieve from the database table. If not specified, all columns will be returned.

```php
$qb->table("table_name")->select("col1", "col2", "col3");
```

The select() method may be called more than once.

```php
$qb->table("table_name")->select("username");
if ($includeEmail) {
    $qb->select("email");
}
```

### Where Clauses

There are a variety of ways to provide information to the query builder to build WHERE clauses.
There are some common parameters used between the various clauses:

- string $column: A string containing the name of a column.
- string $operation: A string with a operation to use for the WHERE filtering, such as `=`, `<=`, `like`, `is`, `regexp`, etc.
- mixed $value: Value to compare against. You can pass in a variety of types, including NULL, numbers, strings, arrays, and DateTime objects and all should be escaped correctly.
- string $type: One of "and" or "or" which determines how to add the WHERE clause to the query. The default is "and."

#### where(string $column, string $value): TauDbQuery

Adds an AND WHERE condition to a query where `$column` will equal `$value`.

```php
$qb->table("users")->where("username", ["Peter", "Paul", "Mary"])->where("email", "bob@example.com");
```

Produces:

```sql
SELECT * FROM `users` WHERE `username` IN ('Peter', 'Paul', 'Mary') AND `email` = "bob@example.com"
```

<br>

#### where(string $column, string $operation, string $value, string $type = "and"): TauDbQuery

Adds a WHERE condition with a specified comparison operator, such as `=`, `<=` `LIKE`, etc.
Specifying `$type` will change add the WHERE condition as an OR instead of an AND.

```php
$qb->table("users")->where("username", "like", "bob%")->where("user_id", "<", 10, "or");
```

Produces:

```sql
SELECT * FROM `users`  WHERE `username` like 'bob%' OR `user_id` < 10
```

<br>

#### where(array $clauses, string $type = "and"): TauDbQuery

Alias for `whereArray()`. Please see the information on the `whereArray()` function for details.

<br>

#### where(Closure $function, string $type = "and"): TauDbQuery

Create a group of where conditions enclosed with `(` and `)`. Often used for OR conditions.

```php
$db
    ->table("users")
    ->where("user_id", "<", 10)
    ->where(function($qbInner) {
        $qbInner->where("user_type", "admin");
        $qbInner->where("user_id", "<", 100);
    }, "or");
```

Produces:

```sql
SELECT * FROM `users` WHERE `user_id` < 10 OR (`user_type` = 'admin' AND `user_id` < 100)
```

#### orWhere(string $column, string $value): TauDbQuery
#### orWhere(string $column, string $operation, string $value): TauDbQuery
#### orWhere(Closure $function): TauDbQuery

You can use the `orWhere` function to create `OR` queries. This is equivalent to specifying `or`
as the `$type` in the `where()` method.

```php
$db
    ->table("users")
    ->where("user_id", 10)
    ->orWhere("username", ["Peter", "Paul", "Mary"]);
```

Produces

```sql
SELECT * FROM `users`  WHERE `user_id` = 10 OR `username` in ('Peter', 'Paul', 'Mary')
```

```php
$db
    ->table("users")
    ->where("user_id", "<", 10)
    ->orWhere(function($qbInner) {
        $qbInner->where("user_type", "admin");
        $qbInner->where("user_id", "<", 100);
    });
```

Produces:

```sql
SELECT * FROM `users` WHERE `user_id` < 10 OR (`user_type` = 'admin' AND `user_id` < 100)
```

```php
$db
    ->table("users")
    ->where("user_id", "<", 10)
    ->where(function($qbInner) {
        $qbInner->where("user_type", "admin");
        $qbInner->where("user_id", "<", 100);
    }, "or");
```

Produces:

```sql
SELECT * FROM `users` WHERE `user_id` < 10 OR (`user_type` = 'admin' AND `user_id` < 100)
```

<br>

#### whereArray(array $wheres): TauDbQuery

Passing an array of key/value pairs is another way to pass in WHERE conditions. This will make a set of AND WHERE clauses based on the keys and values. 

```php
$db
    ->table("users")
    ->where(["user_id" => 10, "username" => "bob"]);
```

Produces:

```sql
SELECT * FROM `users` WHERE (`user_id` = 10 AND `username` = 'bob')
```


### Reading Data

#### fetch(): stdClass[]

Fetch all rows

#### first(): stdClass

Fetch first row

#### pairs(): array

Fetch key/value pairs

#### value(): mixed

Fetch a single value

#### find(string $value): stdClass|false

Find the first row with the column `id` having the matching value. This will only
work if the database table is indexed by a column named `id`.

#### find(string $column, mixed $value): stdClass|false

Find the first row with the specified column having the specified value.

#### find($column, $operation, $value): stdClass|false

Find the first row with the specified column compared with the specified value.

#### findAll(string $value, mixed $value): stdClass[]

Find all rows with the specified column having the specified value.

#### findAll($column, string $operation, mixed $value): stdClass[]

Find all rows with the specified column compared with the specified value.

#### pluck

### Casting Data

#### cast

### Caching Data

#### ttl

### Writing Data

#### insert

#### update

#### upsert