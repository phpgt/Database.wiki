The `Settings` class describes where queries live and how a connection should be made.

## Constructor arguments

The constructor accepts:

1. query base directory
2. driver
3. schema, database name, or SQLite file path
4. host
5. port
6. username
7. password
8. connection name
9. collation
10. charset
11. initial SQL to run after connecting

In many projects we only need the first three arguments for SQLite, or the first seven for MySQL or PostgreSQL.

## Driver constants

The built-in driver constants are:

- `Settings::DRIVER_SQLITE`
- `Settings::DRIVER_MYSQL`
- `Settings::DRIVER_POSTGRES`
- `Settings::DRIVER_SQLSERVER`

There is also `Settings::SCHEMA_IN_MEMORY` for an in-memory SQLite database.

## Required PHP drivers

The configured PDO driver must be available in the PHP runtime running the application. A missing driver throws `MissingDriverException` before connection options or credentials are used. See [[Missing PDO drivers]] for checking and enabling the correct extension.

## Common examples

SQLite:

```php
$settings = new Settings(
	"query",
	Settings::DRIVER_SQLITE,
	"app.sqlite"
);
```

SQLite in memory:

```php
$settings = new Settings(
	"query",
	Settings::DRIVER_SQLITE,
	Settings::SCHEMA_IN_MEMORY
);
```

MySQL:

```php
$settings = new Settings(
	"query",
	Settings::DRIVER_MYSQL,
	"app_db",
	"localhost",
	3306,
	"app_user",
	"app_pass"
);
```

## Immutable helpers

`Settings` uses immutable helpers, so changing one value returns a new object.

```php
$reportingSettings = $settings
	->withConnectionName("reporting")
	->withHost("db.internal")
	->withPort(3307);
```

Available helpers include:

- `withBaseDirectory()`
- `withDriver()`
- `withSchema()`
- `withHost()`
- `withPort()`
- `withUsername()`
- `withPassword()`
- `withConnectionName()`
- `withoutSchema()`
- `withCharset()`
- `withCollation()`
- `withInitQuery()`

## Charset, collation, and init SQL

The defaults are `utf8mb4` and `utf8mb4_general_ci`.

If we need to change those values, we can do so explicitly:

```php
$settings = $settings
	->withCharset("utf8mb4")
	->withCollation("utf8mb4_unicode_ci");
```

If the connection needs one or more statements to run as soon as it opens, we can use `withInitQuery()`:

```php
$settings = $settings->withInitQuery(implode(";", [
	"pragma foreign_keys = on",
	"pragma busy_timeout = 5000",
]));
```

## Extra PDO configuration

`Settings::setConfig()` allows us to merge additional connection configuration into the defaults:

```php
$settings->setConfig([
	"options" => [
		PDO::ATTR_PERSISTENT => false,
	],
]);
```

This is mainly useful when we need to adjust the underlying PDO options.

## PHP query namespaces

If we use PHP query collection classes, the default namespace is `\App\Query`.

We can change that at the `Database` or `QueryCollection` level:

```php
$db->setAppNameSpace("MyProject\\Query");
```

That is covered in more detail on [[Query collections]].

> [!NOTE]
> In WebEngine we usually express these settings in `config.ini` instead of constructing `Settings` manually. The framework then creates the database service for us.

---

Next, move on to [[Query collections]] to see how query names map to files and PHP classes.
