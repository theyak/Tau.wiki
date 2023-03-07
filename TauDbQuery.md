## Introduction

The `TauDbQuery` class provides a minimal query builder for use with the `TauDb` class.

This document is divided into two sections.

1. Examples, including various ways of invoking TauDbQuery()
2. Documentation of each method, which comes directly from the code itself.

## Examples

Simple example:
```php
$staff = (new TauDbQuery($db))->table("users")->findAll("user_type", "staff");
```

Using a function to create the TauDbQuery object will likely simplify your coding if you have a global TauDb object.
```php
// Assumes $db is a global variable of type TauDb
function db($table = null) {
    global $db;
    return new TauDbQuery($db, $table);
}

$staff = db("users")->findAll("user_type", "staff");

// Arrays work
$admins = db("users")->findAll("user_type", ["admin", "owner", "founder"]);

// DateTime objects work
$newUsers = db("users")->findAll("created_at", ">", new DateTime("-1 week"));
```

With 60 seconds cache:
```php
$qb = new TauDbQuery($db);
$staff = $qb
    ->table("users")
    ->select("user_id", "username", "email")
    ->ttl(60)
    ->findAll("user_type", "staff");
```

Casting to an object:
```php
#[dbtable("users")]
class User {
    public int $user_id;
    public string $username;
    public string $email;
    public string $user_type;
}

// Because $user_id is declared as an int, the user_id value will be 
// casted to an integer instead of being stored as a string
$qb = new TauDbQuery($db);
$staff = $qb->cast(User::class)->findAll("user_type", "staff");
```
Did you notice in the example above `table()` was missing? This is because the class was annotated with `#[dbtable("users")]` so the query builder saw that and used the `users` table. This will only work in PHP 8.0+.

Two where conditions along with offset and limit
```php
$rows = (new TauDbQuery($db))
    ->table("users")
    ->select("first_name", "last_name")
    ->where("user_id", "<", 10)
    ->where("created_at", "2022-01-01")
    ->limit(2)
    ->offset(5)
    ->fetch();
```

A where condition OR'd with another grouped where condition:

```php
$rows = (new TauDbQuery($db))
    ->table("users")
    ->select("first_name", "last_name")
    ->where("user_id", "<=", 10)
    ->orWhere(function($t) {
        $t->where("user_id", ">=", 100);
        $t->where("user_id", "<=", 1000);
    })
    ->order("user_id")
    ->fetch();
```

Joins and aliases are supported:
```php
$rows = (new TauDbQuery($db))
    ->table("users as u")
    ->select("u.first_name", "u.last_name", "p.subject", "p.message")
    ->leftJoin("posts as p", "u.user_id", "=", "p.user_id")
    ->where("u.user_id", 10)
    ->order("p.post_id")
    ->fetch();
```

Sometimes you need raw data, which will make you ask, "why am I even using a query builder?":
You can use either the instance variable, e.g., `$qb->raw()` or class, e.g., `TauDbQuery::raw()`.
```php
$rows = (new TauDbQuery($db))
    ->table("users")
    ->select("user_id", $qb->raw('CONCAT(first_name, " ", last_name)'))
    ->where("created_at", ">=", new DateTime("-1 day"))
    ->fetch();
```

## API

```php
/**
 * Create new query builder
 *
 * @param  TauDb $db
 * @param  TauDbTable|string $table
 */
public function __construct($db = null, $table = null)

/**
 * Set TauDb object to use for queries. This will generally
 * be called via the constructor, but if you want to set the
 * TauDb instance after instantiating the class this can be used.
 *
 * @param  TauDb $db
 * @return $this
 */
public function db($db)

/**
 * Set table name to select from
 *
 *     ->table("users");
 *     ->table("users", "u");
 *     ->table("users as u");
 *
 * @param  string $table Table name
 * @param  string $alias optional alias for table
 * @return $this
 */
public function table($table, $alias = null)

/**
 * Insert data in database
 *
 *     ->insert(["username" => "bob", "email" => "bob@bob.com"])
 *
 * @param  array $data
 */
public function insert($data)

/**
 * Update data in database
 *
 *     ->where("username", "bob")->update(["email" => "bob@bob.com"])
 *
 * @param  array $data
 */
public function update($data)

/**
 * Perform an upsert operation to database
 *
 *     ->upsert(['username' => 'bob', 'email' => 'bob@bob.com'], ['email' => 'bob@bob.com])
 *
 * @param  array $insert
 * @param  array $update
 */
public function upsert($insert, $update = null)

/**
 * Delete one or more rows from table
 *
 *     ->table("users")->where(["user_id" => 10])->delete()
 */
public function delete()

/**
 * Drop table
 *
 *     ->table("users")->drop()
 */
public function drop()

/**
 * Truncate table
 *
 *     ->table("users")->truncate()
 */
public function truncate()


/**
 * Check if table exists
 *
 *     ->table("users")->exists()
 *
 * @return bool
 */
public function exists()

/**
 * Check if table has column
 *
 *     ->table("users")->hasColumn("username")
 *
 * @param  string|TauDbQuery_Column $column If not provided, first ::select() column is used
 * @return bool
 */
public function hasColumn($column = null)

/**
 * Set field or fields to retrieve from table
 *
 *     ->select("user_id", "username", "email")
 *
 * @param  array|string|TauSqlExpression $fields
 * @return $this
 */
public function select(...$fields)

/**
 * Performs a SUM operation on the specified column or array of columns
 *
 * @param  array|string|TauSqlExpression|TauDbQuery_Column $fields
 * @return $this
 */
public function sum(...$fields)

/**
 * Performs an AVG operation on the specified column or array of columns
 *
 * @param  array|string|TauSqlExpression|TauDbQuery_Column $fields
 * @return $this
 */
public function avg(...$fields)

/**
 * Performs a MIN operation on the specified column or array of columns
 *
 * @param  array|string|TauSqlExpression|TauDbQuery_Column $fields
 * @return $this
 */
public function min(...$fields)

/**
 * Performs a MAX operation on the specified column or array of columns
 *
 * @param  array|string|TauSqlExpression|TauDbQuery_Column $fields
 * @return $this
 */
public function max(...$fields)

/**
 * Performs a count on the specified column or array of columns
 *
 * @param  array|string|TauSqlExpression|TauDbQuery_Column $fields
 * @return $this
 */
public function count(...$fields)

/**
 * Performs a concatination operation among a set of fields
 * separated by a string. This is probably the most common usage
 * of SQL's CONCAT. The last parameter may be prefixed with "as "
 * in order to assign an alias to the column.
 * If you need something more complex, you will probably need
 * to use ->raw() or TauDb::raw().
 *
 *   ->implode(" ", "first_name", "last_name", "as name")
 *
 * @param  string $separator
 * @param  array $fields List of field names. Field names are generally strings, but may
 *                       also be TauSQLExpressions. The last element may be prefixed with
 *                       "as " in order to give an alias to the column
 * @return $this
 */
public function implode($separator, ...$fields)

/**
 * Performs a specified operation on the specified column or array of columns.
 * The aggregate functions sum(), avg(), min(), max(), and count() use this 
 * function under the hood.
 *
 *    ->selectFunction("UPPER", ["first_name", "last_name"])
 *
 * @param  string Name of SQL function to use
 * @param  array|string|TauSqlExpression|TauDbQuery_Column $fields
 * @return $this
 */
public function selectFunction($fn, ...$fields)

/**
 * Add a join statement to the query
 *
 *     ->join('posts', 'users.id', '=', 'posts.user_id')
 *
 * @param  TauDbTable|string  $table The table to join - As a string, it can contain an "as" alias
 * @param  string|Closure $srcField Field to join on or a closure with one or more "on()" clauses.
 * @param  string $operator The operator to compare fields against
 * @param  string $destField Field to compare with
 * @param  string $type The type of join. One of left, right, inner, outer. Defaults to LEFT
 * @return $this
 */
public function join($table, $srcField, $operator = null, $destField = null, $type = "LEFT")

/**
 * Add a left join statement to the query
 *
 *     ->leftJoin('posts', 'users.id', '=', 'posts.user_id')
 *
 * @param  TauDbTable|string  $table The table to join - As a string, it can contain an "as" alias
 * @param  string|Closure $srcField Field to join on or a closure with one or more "on()" clauses.
 * @param  string $operator The operator to compare fields against
 * @param  string $destField Field to compare with
 * @return $this
 */
public function leftJoin($table, $srcField, $operator, $destField)

/**
 * Add a right join statement to the query
 *
 *     ->rightJoin('posts', 'users.id', '=', 'posts.user_id')
 *
 * @param  TauDbTable|string  $table The table to join - As a string, it can contain an "as" alias
 * @param  string|Closure $srcField Field to join on or a closure with one or more "on()" clauses.
 * @param  string $operator The operator to compare fields against
 * @param  string $destField Field to compare with
 * @return $this
 */
public function rightJoin($table, $srcField, $operator, $destField)

/**
 * Add an inner join statement to the query
 *
 *     ->innerJoin('posts', 'users.id', '=', 'posts.user_id')
 *
 * @param  TauDbTable|string  $table The table to join - As a string, it can contain an "as" alias
 * @param  string|Closure $srcField Field to join on or a closure with one or more "on()" clauses.
 * @param  string $operator The operator to compare fields against
 * @param  string $destField Field to compare with
 * @return $this
 */
public function innerJoin($table, $srcField, $operator, $destField)

/**
 * Add an outer join statement to the query
 *
 *     ->outerJoin('posts', 'users.id', '=', 'posts.user_id')
 *
 * @param  TauDbTable|string  $table The table to join - As a string, it can contain an "as" alias
 * @param  string|Closure $srcField Field to join on or a closure with one or more "on()" clauses.
 * @param  string $operator The operator to compare fields against
 * @param  string $destField Field to compare with
 * @return $this
 */
public function outerJoin($table, $srcField, $operator, $destField)

/**
 * Add a basic where clause to the query. This can take parameters in
 * a variety of formats, such as:
 *
 *     ->where(["username" => "bob", "email" => "bob@bob.com"])
 *     ->where("username", "bob")->where("email", "bob@bob.com")
 *     ->where("username", ["John", "Paul", "George", "Ringo"])
 *     ->where("user_id", "<", 10)
 *     ->where("username", "like", "bob%")
 *     ->where("deleted_at", null)
 *     ->where("creatad_at", ">", new DateTime("-1 week"))
 *     ->where(function($qb) {
 *         $qb->where("username", "bob");
 *         $qb->orWhere("email", "bob@bob.com");
 *     })
 *
 * @param  string|array|Closure $field
 * @param  mixed $operation
 * @param  mixed $value
 * @return $this
 */
public function where($field, $operation = null, $value = null, $type = "and")

/**
 * Add a basic where clause to the query based on a key/value array.
 *
 *     ->whereArray(["username" => "bob", "email" => "bob@bob.com"])
 *     ->whereArray(["username" => "bob", "email" => "bob@bob.com"], "or")
 *
 * @param  array $keyval
 * @param  string $type One of "and" or "or"
 * @return $this
 */
public function whereArray($keyval, $type = "and")

/**
 * Adds a WHERE condition that should be OR'd with the previous condition
 *
 * username = "bob" OR email = "bob@bob.com"
 *
 *     ->where("username", "bob")->orWhere("email", "bob@bob.com")
 *
 * user_id = 10 OR (user_id = 12 AND subject like "%help%"):
 *
 *     ->where("user_id", 10")->orWhere(function($qb) {
 *         $qb->where("user_id", 12);
 *         $qb->where("subject", "like", "%help%");
 *     })
 *
 * @param  string|array|Closure $field
 * @param  mixed $operation
 * @param  mixed $value
 * @return $this
 */
public function orWhere($callable, $operation = null, $value = null)

/**
 * Set GROUP BY condition
 *
 *    ->group("age")
 *
 * @param  string|TauSqlExpression $field
 * @return $this
 */
public function group($field)

/**
 * Set ORDER BY condition
 *
 *    ->order("username")
 *
 * Order descending:
 *
 *    ->order("username", true)
 *    ->order("username", "desc")
 *
 * @param  string|TauSqlExpression $field
 * @param  bool|"desc" $desc
 * @return $this
 */
public function order($field, $desc = false)

/**
 * Set the maximum number of rows to return
 *
 *     ->limit(10)
 *
 * @param  int $limit
 * @return $this
 */
public function limit($limit)

/**
 * Set number of rows to skip before selecting rows
 *
 *     ->offset(20)
 *
 * @param  int $offset
 * @return $this
 */
public function offset($offset)

/**
 * Sets the name of the ID column. This column will be used to search
 * with the `find()` method and set the array indexes for `pluck()`,
 * `fetch()` and `findAll()`.
 *
 * Use first column (pluck, fetch, and findAll ony):
 *
 *     ->id()
 *
 * Use specified column:
 *
 *     ->id("username")
 *
 * @param  string|true Name of ID column. Can use `true` to assume first column in fetch() and findAll() calls.
 */
public function id($id = true)

/**
 * For those brave, set a raw SQL query. Overrides everything else!
 * There is very very dumb logic for escaping named parameters.
 * It's just a str_replace. There is no tokenizing to make sure
 * the same key doesn't exist in a string value or in multiple
 * places in your your query. Use at your own risk.
 *
 * Raw query:
 *
 *     ->query('SELECT username FROM users WHERE user_id = 12')->first();
 *
 * Raw query with parameters:
 *
 *     ->query('SELECT username FROM users WHERE user_id < :userId', [':userId' => 12])->fetchAll();
 *
 * @param  string $sql The raw query string
 * @param  array $params Named parameters
 * @return $this
 */
public function query($sql, $params = [])

/**
 * Fetch a single value from the database. Basically returns the first
 * field of the first row returned from a query.
 *
 *    ->value()
 *
 * @return string
 */
public function value()

/**
 * Pluck the values of a column, or key/value pairs
 *
 * Fetch a single column:
 *
 *     ->pluck("username")
 *
 * Fetch key value pairs by specifying ID
 *
 *     ->id("username")->pluck("email")
 *
 * Fetch key value pairs via $key parameter
 *
 *     ->pluck("email", "username")
 *
 * @param  string $column
 * @param  string $key If provided, uses column as a key to result set
 * @return array
 */
public function pluck($column, $key = null)

/**
 * Find a row based on an ID or single equality condition.
 * There are several ways to use this function.
 *
 * 1. Pass a single value, which will search the table based on the "id" column
 *
 *     ->table("users")->find(3)
 *     ->table("users")->id("user_id")->find(3)
 *
 * 2. Pass in two values, the first of which is the name of the column to search and the second is the value
 *
 *     ->table("user_id", 3)
 *
 * 3. Parameters matching a call to ->where()
 *
 *     ->table("user_id", "=", 100)
 *
 * @param  mixed $id Column name, ID value, or where expression
 * @param  mixed If provided, the value to search
 * @return stdClass|boolean false if no row found
 */
public function find()

/**
 * Find a rows based on an ID or single equality condition.
 * There are a couple ways to use this function.
 *
 * 1. Pass in two values, the first of which is the name of the column to search and the second is the value
 *
 *    ->findAll("user_type", "admin")
 *
 * 2. Parameters matching ->where()
 *
 *    ->findAll("user_type", "in", ["staff", "admin"])
 *
 * You can specify the column to use for the index of each row in the array with ->id()
 *
 *    ->id("username")->findAll("user_type", "in", ["staff", "admin"])
 *
 * Or just use the first column of the result
 *
 *    ->id()->findAll("user_type", "in", ["staff", "admin"])
 *
 * @param  mixed $id Column name, ID value, or where expression
 * @param  mixed If provided, the value to search
 * @return stdClass[] false if no row found
 */
public function findAll()

/**
 * Fetch a column from a database SELECT query
 *
 *     ->select("username")->column()
 *
 * @return array
 */
public function column()

/**
 * Fetch key value pairs from the database. First value in result set is
 * used as array key and second value in result set is set as value.
 *
 *     ->select("username", "email")->pairs()
 *
 * @return array
 */
public function pairs()

/**
 * Fetch first row from query
 *
 *     ->where("user_id", 10)->first()
 *
 * @return stdClass|bool
 */
public function first()

/**
 * Fetch all rows from query
 *
 *     ->where("created_at", ">", new DateTime("-1 month"))->fetch()
 *
 * The return result can be indexed by the first column in each row
 *
 *     ->where("created_at", ">", new DateTime("-1 month"))->fetch(true)
 *     ->id(true)->where("created_at", ">", new DateTime("-1 month"))->fetch()
 *
 * Thre return result can be indexed by a specified column
 *
 *     ->where("created_at", ">", new DateTime("-1 month"))->fetch("email")
 *     ->id("email")->where("created_at", ">", new DateTime("-1 month"))->fetch()
 *
 * @param  bool|string $id Indicates that result should be indexed by ID instead of 0...n.
 *   Specify a string to indicate column name to index by. Specify true to index by first column.
 * @return stdClass[]
 */
public function fetch($id = false)

/**
 * Execute a raw query. Be very very careful with this. It's really
 * not something you should be doing with a query builder, but some
 * people insist. Very limited and dumb support for escaping named
 * parameters. There is no tokenization, so if the token exists
 * anywhere in the query, it will be replaced.
 *
 *     ->exec(
 *         'UPDATE users SET username = :username WHERE user_id = :userId',
 *         [
 *             ":username" => "Johnny",
 *             ":userId" => 12
 *         ]
 *     )
 * @param  string $sql The raw query string
 * @param  array $params Named parameters
 * @return void
 */
public function exec($sql, $params)

/**
 * Cast an object of one type (usually stdclass) to another via shallow copy.
 *
 *     ->cast(User::class)
 *
 * A best guess of property type is made based on docblocks or defined type.
 *
 * class User {
 *     public int $user_id;
 *     public string $username;
 * }
 *
 * You can also specify a table name via class attributes in PHP 8.0+
 *
 * #[dbtable("users")]
 * class User {
 *     public int $user_id;
 *     public string $username;
 * }
 *
 * @param  string $class Class name to cast to
 * @param  bool $allProeprties Whether to copy all properties, regardless if they've been defined in class
 * @return $this
 */
function cast($class, $allProperties = false)

/**
 * Cast one or more fields to a specific type. This is applied after
 * fetch so use aliased names when available.
 *
 *   ->castField("int", "user_id", "login_count")
 *   ->castField("DateTime", "created_at", "updated_at");
 *
 * @param  string $type Scalar type "int", "bool", or "float". May also be a class name
 * @param  string[] ...$fields Fields to cast.
 * @return $this
 */
function castField($type, ...$fields)

/**
 * Cast one or more fields to an int. This is applied after
 * fetch so use aliased names when available.
 *
 *   ->int("user_id", "login_count")
 *
 * @param  string[] ...$fields Fields to cast.
 * @return $this
 */
function int(...$fields)

/**
 * Cast one or more fields to a float. This is applied after
 * fetch so use aliased names when available.
 *
 *   ->float("movie_rating")
 *
 * @param  string[] ...$fields Fields to cast.
 * @return $this
 */
function float(...$fields)

/**
 * Cast one or more fields to a boolean. This is applied after
 * fetch so use aliased names when available.
 *
 *   ->bool("is_admin")
 *
 * @param  string[] ...$fields Fields to cast.
 * @return $this
 */
function bool(...$fields) 

/**
 * Time to live if cache is in use in TauDb object
 *
 * @param  int $ttl Time to live, in seconds
 * @return $this
 */
function ttl($ttl)

/**
 * Return the query that would be run as a string
 */
public function __toString()
```