`Database` accepts more than one `Settings` object, which allows us to work with more than one named connection in one place.

## Creating named connections

Each connection needs its own name:

```php
use GT\Database\Connection\Settings;
use GT\Database\Database;

$catalogSettings = (new Settings(
	"catalog-query",
	Settings::DRIVER_SQLITE,
	"catalog.sqlite"
))->withConnectionName("catalog");

$analyticsSettings = (new Settings(
	"analytics-query",
	Settings::DRIVER_SQLITE,
	"analytics.sqlite"
))->withConnectionName("analytics");

$db = new Database($catalogSettings, $analyticsSettings);
```

## Selecting the connection per call

`queryCollection()` accepts the connection name as its second argument:

```php
$catalog = $db->queryCollection("product", "catalog");
$analytics = $db->queryCollection("event", "analytics");
```

`executeSql()` accepts the connection name as its third argument:

```php
$db->executeSql(
	"create table event(id integer primary key autoincrement, action text)",
	[],
	"analytics"
);
```

## Keeping collections separate

This arrangement lets us keep unrelated database concerns apart:

```php
$catalog->insert("insert", "Keyboard");
$analytics->insert("insert", "login");
```

That makes the target connection explicit at the point we select the collection.

## Switching the current connection

There is also `setCurrentConnectionName()` on `Database`.

```php
$db->setCurrentConnectionName("analytics");
```

After that, calls made through `Database::query()` use that connection until it is changed again.

In practice, using the connection name directly in `queryCollection()` or `executeSql()` is usually easier to follow because it keeps the choice local to the code that needs it.

## Inspecting the driver

If we need the underlying driver wrapper, `getDriver()` also accepts a connection name:

```php
$driver = $db->getDriver("analytics");
```

That gives us access to the resolved base directory, connection name, and underlying PDO-backed connection.

---

Next, move on to [[Database migrations]].
