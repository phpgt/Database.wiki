The `Settings` class describes where queries live and how to connect to the database.

## The constructor at a glance

The constructor arguments are:

1. base query directory
2. driver
3. schema or SQLite file path
4. host
5. port
6. username
7. password
8. connection name
9. collation
10. charset
11. initial SQL to run after connecting

In practice, most projects only need the first three for SQLite, or the first seven for a server database.

## Common driver examples

SQLite:

```php
$settings = new Settings(
	"query",
	Settings::DRIVER_SQLITE,
	"app.sqlite"
);
```

MySQL:

```php
$settings = new Settings(
	"query",
	Settings::DRIVER_MYSQL,
	"my_website",
	"localhost",
	3306,
	"app_user",
	"app_pass",
);
```

## Immutable configuration helpers

`Settings` uses an immutable style. If we change one value, we get back a new object.

```php
$reportingSettings = $settings
	->withConnectionName("reporting")
	->withHost("db.internal")
	->withPort(3307);
```

This keeps connection changes explicit and third parties cannot modify them.

## Multiple connections

If we add more than one `Settings` object to `Database`, each connection can have its own name.

```php
use Gt\Database\Database;

$db = new Database($mainSettings, $reportingSettings);

$rows = $db->queryCollection("event", "reporting")
	->fetchAll("listRecent");
```

For raw SQL, the connection name is the third argument:

```php
$db->executeSql("select 1", [], "reporting");
```

## PHP query namespace

If we use PHP query classes instead of SQL files, the default namespace is `\App\Query`.

```php
$db->setAppNameSpace("MyWebsite\\Query");
```

> [!NOTE]
> In WebEngine, most projects express these settings in `config.ini` rather than building `Settings` manually. The framework then constructs the database service for you. The WebEngine guide is at https://www.php.gt/docs/webengine/database.

---

Next, move on to [[Query collections]] to see how query names map cleanly to files and classes.
