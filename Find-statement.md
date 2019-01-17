`Find` statement builder in Jaguar is equivalent to SQL's `SELECT` statement. It can be used to fetch one or multiple records from the database.

# Selecting on table

The table is selected when a new `Find` builder is instantiated. In this example below, find statement will be executed on "people" table.

```dart
var find = Find("people");
```

## Table alias

The `alias` parameter lets us pick an alias for the main table we are selecting on. This alias can be later used in column selection and where clauses in place of the original table name.

```dart
var find = Find("people", alias: 'p');
```

The above statement is equivalent to:

```sql
SELECT * from people as p;
```

# Selecting columns

`selAll` method can be used to request fetching of all columns from the database.

```dart
var find = Find("people").selAll();
```

The above statement is equivalent to:

```sql
SELECT * from people as p;
```

Individual columns can be selected using `sel` method.

```dart
var find = Find("people").sel('name').sel('age');
```

The above statement is equivalent to:

```sql
SELECT name, age from people;
```

Use `alias` optional parameter of `sel` method to 

> TODO



  /// Selects a [column] to be fetched. Use [alias] to alias the column name.
  Find sel(String column, [String alias]) {
    _column.add(SelColumn(column, alias));
    return this;
  }

  /// Selects a [column] to be fetched. Use [alias] to alias the column name.
  Find selAll() {
    _column.add(SelColumn('*'));
    return this;
  }

  /// Selects a [column] to be fetched. Use [alias] to alias the column name.
  Find selAllFromTable(String table) {
    _column.add(SelColumn('$table.*'));
    return this;
  }

  /// Selects many [columns] to be fetched. Use [alias] to alias the column name.
  Find selMany(Iterable<String> columns, [String alias]) {
    for (String columnName in columns) {
      final String name = columnName;
      _column.add(SelColumn(name));
    }
    return this;
  }

  /// Selects a [column] to be fetched from the [table]. Use [alias] to alias
  /// the column name.
  Find selIn(String table, String column, [String alias]) {
    final String name = table + '.' + column;
    _column.add(SelColumn(name, alias));
    return this;
  }

  /// Selects many [columns] to be fetched in the given [table]. Use [alias] to
  /// alias the column name.
  Find selManyIn(String table, List<String> columns) {
    for (String columnName in columns) {
      final String name = table + '.' + columnName;
      _column.add(SelColumn(name));
    }
    return this;
  }

# Filtering

> TODO

# Joining

> TODO

# Executing the find statement

```
Person person = await find.exec(adapter).oneTo(Person.from);
```