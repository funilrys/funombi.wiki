* Database
* Debugger

# Database

For database connection please complete the following **predefined constants**.

## File location
```
App/Config/Database.php
```

## Namespace
```php
namespace App\Config
```

## Constants

```php
DB_HOST // Used to get the host to connect with
DB_NAME // Name of the database to connect to
DB_USER // Username for database access
DB_PASSWORD // Password according to username
```

# Debugger
For the debugger we use [Kint](https://github.com/raveren/kint) debugger tool. 

## File location
```
App/Config/Debugger
```

## Namespace
```php
namespace App\Config
```

## Constants

```php
SHOW_DEBUGGER // true:Show | false:Hide
SHOW_TRACE // true:Show | false:Hide
```

## Complements

### `SHOW_TRACE`
If the constant `SHOW_TRACE` is set to `true`, the debugger is 

