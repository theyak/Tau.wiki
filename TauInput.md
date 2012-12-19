The TauInput module is a helper class for HTTP query and post variables



# Static Methods

**::int($fields, $default = 0, $post_only = false)**

Parameters:
<table>
    <tr>
        <td>$fields</td>
        <td>string|array</td>
        <td>
            Name of field or fields to retrieve. If more than one field is specified in an array,
            all fields will be searched until one is found.
        </td>
    </tr>
    <tr>
        <td>$default</td>
        <td>mixed</td>
        <td>
            Default value if field(s) does not exist.
        </td>
    </tr>
    <tr>
        <td>$post_only</td>
        <td>boolean</td>
        <td>
            Whether to only search post query parameters.
        </td>
    </tr>
</table>

```php5
$user_id = TauInput::int('user_id');

// Look for class id in the post fields cid, class_id, and id. If
// none found, return false.
$class_id = TauInput::int(array('cid', 'class_id', 'id'), false, true);
```

Return:
Value of field or the value of **$default** if it does not exist.

<br>
<br>
<br>

**::string($fields, $default = '', $post_only = false)**

Parameters:
<table>
    <tr>
        <td>$fields</td>
        <td>string|array</td>
        <td>
            Name of field or fields to retrieve. If more than one field is specified in an array,
            all fields will be searched until one is found.
        </td>
    </tr>
    <tr>
        <td>$default</td>
        <td>mixed</td>
        <td>
            Default value if field(s) does not exist.
        </td>
    </tr>
    <tr>
        <td>$post_only</td>
        <td>boolean</td>
        <td>
            Whether to only search post query parameters.
        </td>
    </tr>
</table>

```php5
$username = TauInput::string('username');

// Look for username in post fields username and name.
// If none found, return false.
$classname = TauInput::int(array('username', 'name'), false, true);
```

Return:
Value of field or the value of **$default** if it does not exist.

<br>
<br>
<br>

**::post($field)**

Parameters:
<table>
    <tr>
        <td>$field</td>
        <td>Name of post parameter field.</td>
    </tr>
</table>

Example:

```php5
$user_id = TauInput::post('user_id');
```

Return:
Value of field or **false** if it does not exist.

<br>
<br>
<br>

**::get($field)**

Parameters:
<table>
    <tr>
        <td>$field</td>
        <td>Name of query parameter field.</td>
    </tr>
</table>

Example:

```php5
$user_id = TauInput::get('user_id');
```

Return:
Value of field or **false** if it does not exist.

<br>
<br>
<br>

**::cookie($field)**

Parameters:
<table>
    <tr>
        <td>$field</td>
        <td>Name of cookie.</td>
    </tr>
</table>

Example:

```php5
$user_id = TauInput::cookie('user_id');
```

Return:
Value of cookie or **false** if it does not exist.

<br>
<br>
<br>

**::files($field)**

Parameters:
<table>
    <tr>
        <td>$field</td>
        <td>Name of post parameter field.</td>
    </tr>
</table>

Example:

```php5
$user_id = TauInput::files('file');
```

Return:
Value of field or **false** if it does not exist.

<br>
<br>
<br>

**::request($field)**

Parameters:
<table>
    <tr>
        <td>$field</td>
        <td>Name of get, post, or cookie parameter field.</td>
    </tr>
</table>

Example:

```php5
$user_id = TauInput::request('user_id');
```

Return:
Value of field or **false** if it does not exist.

<br>
<br>
<br>

