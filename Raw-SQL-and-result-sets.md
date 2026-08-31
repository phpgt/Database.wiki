Most of the time a named query file is the clearest option. Raw SQL is still available when creating a file would not improve anything.

## `query()`

`Database::query()` executes a named query and always returns a `ResultSet`.

```php
$result = $db->query("user/getById", 42);
$row = $result->fetch();
```

The higher-level helpers such as `fetch()`, `fetchAll()`, `insert()`, `update()`, and `delete()` are all small wrappers around this flow.

## `executeSql()`

`executeSql()` runs a SQL string directly:

```php
$result = $db->executeSql("select count(*) as total from user");
```

This is a good fit for one-off statements, setup code, or administration tasks.

If we have multiple named connections, the third argument selects the connection:

```php
$result = $db->executeSql(
	"select count(*) as total from event",
	[],
	"analytics"
);
```

## Working with `ResultSet`

Whether the SQL came from a file, a PHP query class, or `executeSql()`, the returned object is the same.

Useful methods are:

- `fetch(): ?Row`
- `fetchAll(): array<Row>`
- `affectedRows(): int`
- `lastInsertId(): string`
- `asArray(): array`
- `getFieldList(): array`

`ResultSet` is also iterable and countable:

```php
$rows = $db->fetchAll("user/getAllActive");

foreach($rows as $row) {
	echo $row->getString("email"), PHP_EOL;
}

echo count($rows);
```

## Working with `Row`

Each row offers a few different access styles:

```php
$row = $db->fetch("user/getById", 42);

echo $row->email;
echo $row->getString("email");
echo $row->getInt("id");
```

Additional helpers include:

- `get()`
- `contains()`
- `asArray()`
- `getFieldList()`

`Row` is iterable as well, so we can step through its fields when that is useful.

## Multi-statement SQL files

One named query file may contain more than one SQL statement separated by semicolons.

Those statements are split and executed in order, which can be useful for tightly related setup work.

> [!NOTE]
> Multi-statement query files are still query execution. For schema history over time, migrations remain the better tool.

---

Next, move on to [[Type-safe getters]].
