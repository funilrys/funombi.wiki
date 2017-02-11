# Overview
* [Database](https://github.com/funilrys/acadir/wiki/Configuration#database)
  * [File Location](https://github.com/funilrys/acadir/wiki/Configuration#file-location)
  * [Namespace](https://github.com/funilrys/acadir/wiki/Configuration#namespace)
  * [Constants](https://github.com/funilrys/acadir/wiki/Configuration#constants)
* [Debugger](https://github.com/funilrys/acadir/wiki/Configuration#debugger)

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

