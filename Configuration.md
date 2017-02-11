# Overview
* [Database](https://github.com/funilrys/acadir/wiki/Configuration#database)
  * [File Location](https://github.com/funilrys/acadir/wiki/Configuration#file-location)
  * [Namespace](https://github.com/funilrys/acadir/wiki/Configuration#namespace)
  * [Constants](https://github.com/funilrys/acadir/wiki/Configuration#constants)
* [Debugger](https://github.com/funilrys/acadir/wiki/Configuration#debugger)
  * [File Location](https://github.com/funilrys/acadir/wiki/Configuration#file-location-1)
  * [Namespace](https://github.com/funilrys/acadir/wiki/Configuration#namespace-1)
  * [Constants](https://github.com/funilrys/acadir/wiki/Configuration#constants-1)
  * [Complements](https://github.com/funilrys/acadir/wiki/Configuration#complements)
* [Errors](https://github.com/funilrys/acadir/wiki/Configuration#errors)

***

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
/**
* Host of the database
*
* @var string
*/
DB_HOST

/**
* Name of the database
*
* @var string
*/
DB_NAME

/**
* Username to initiate the database connection
*
* @var string
*/
DB_USER

/**
* Password according to DB_USER
*
* @var string
*/
DB_PASSWORD // Password according to username
```

***

# Debugger
For the debugger we use [Kint](https://github.com/raveren/kint) debugger tool. 

## File location
```
App/Config/Debugger.php
```

## Namespace
```php
namespace App\Config
```

## Constants

```php
/**
* Show (true) or hide (false) the debugger
*
* @var boolean
*/
SHOW_DEBUGGER

/**
* Show (true) or hide (false) the trace function
*
* @var boolean
*/
SHOW_TRACE
```

## Complements

### `SHOW_TRACE`
If the constant `SHOW_TRACE` is set to `true`, the debugger will show the paths of the current instance.


***

# Errors

## File location
```
App/Config/Errors.php
```

## Namespace
```php
namespace App\Config
```

## Constants

```php
/**
* Show or hide error message on screen.
* In case it's true, all error message will be save in a file under App/logs/DateOfLog.txt
*
* @var boolean
*/
SHOW_ERRORS
```





