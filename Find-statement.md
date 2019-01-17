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

> TODO

# Filtering

> TODO

# Joining

> TODO

# Executing the find statement

```
Person person = await find.exec(adapter).oneTo(Person.from);
```