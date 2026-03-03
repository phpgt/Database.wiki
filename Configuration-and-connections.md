In this section, we will manually configure one or more database connections using `Settings`.

Note, WebEngine applications do not require database connections setting up manually. Read about [WebEngine's database](https://php.gt/docs/WebEngine/Database).

## Basic settings

```php
$settings = new Gt\Database\Connection\Settings(
	"query",
	Gt\Database\Connection\Settings::DRIVER_SQLITE,
	"app.sqlite"
);
```

Constructor arguments, in order:

1. `baseDirectory` for query collections
2. `driver` (`mysql`, `pgsql`, `sqlite`, `dblib`)
3. `schema` (database name, or sqlite file path)
4. `host`
5. `port`
6. `username`
7. `password`
8. `connectionName`
9. `collation`
10. `charset`
11. `initQuery`

## Immutable configuration pattern

`Settings` and `DefaultSettings` use an immutable style through `with...()` methods.

```php
$settings = $settings
	->withConnectionName("reporting")
	->withHost("db.internal")
	->withPort(3307)
	->withInitQuery("pragma foreign_keys = on");
```

Here, we create a modified copy each time, which keeps configuration changes explicit.

## Multiple connections

```php
$db = new Gt\Database\Database($mainSettings, $analyticsSettings);

$analytics = $db->queryCollection("event", "analytics");
$events = $analytics->fetchAll("listRecent");
```

For raw SQL, we can target a connection directly:

```php
$db->executeSql("select 1", [], "analytics");
```

## Namespace for PHP query collections

By default, PHP query classes are resolved from `\App\Query`.

```php
$db->setAppNameSpace("Acme\\Query");
```

For one specific collection, call `setAppNamespace()` on that `QueryCollection` instance.

---

In the next section, we'll learn how to use [[Query collections]] to organise and encapsulate queries.
