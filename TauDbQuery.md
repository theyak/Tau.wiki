### Introduction

The `TauDbQuery` class provides a minimal query builder for use with the `TauDb` class. As `TauDb` really only supports MyQSL databases, it is currently designed to work only with MySQL databases. (I don't think PostgreSQL would be hard to add to TauDb and TauDbQuery, try it and open a pull request!) 

Examples in this documentation assume that a `TauDbQuery` instance has already been created with

```php
$qb = new TauDbQuery();
```

and thus will be shown with the `$qb` variable.

### Tables and Columns

#### table(string $tableName): void

Specify the table name to use in query.

```php
$qb->table("table_name");
```

#### select(string ...$columns): void

Specify the columns to retrieve from the database table. If not specified, all columns will be returned.

```php
$qb->table("table_name")->select("col1", "col2", "col3");
```

The select() method may be called more than once.

```php
$qb->table("table_name")->select("username");
if ($includeFirstName) {
    $qb->select("first_name");
}
```

### Where Clauses

#### where

#### orWhere

### Reading Data

#### fetch

#### first

#### pairs

#### value

#### find

#### pluck

### Casting Data

#### cast

### Caching Data

#### ttl

### Writing Data

#### insert

#### update

#### upsert