A TauSqlExpression is a container for a string that should not be escaped or otherwise processed before being sent to the database server in a query.

```
$db->update('users', array(
    'login_count' => new TauSqlExpression('login_count + 1'),
    'login_time' => new TauSqlExpression('NOW()')
));
```

# Methods

**__construct($expression = null)**

Initializes the object, optionally setting the expression.
<br>
<br>
<br>
**set($expression)**

Sets the expression.
<br>
<br>
<br>
**get($expression)**

Gets the expression.
<br>
<br>
<br>
**toString()**

Gets the expression.