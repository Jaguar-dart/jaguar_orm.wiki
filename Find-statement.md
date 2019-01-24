[`Find`][Doc.Find] statement builder in Jaguar is equivalent to SQL's `SELECT` statement. It can be used to fetch one or multiple records from the database.

# Selecting on table

The table is selected when a new `Find` builder is instantiated. In the example below, find statement will be executed on "people" table.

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
SELECT * FROM people as p;
```

# Selecting columns

## Selecting all columns

[`selAll`][Doc.Find.selAll] method can be used to request fetching of all columns from the database.

```dart
var find = Find("people").selAll();
```

The above statement is equivalent to:

```sql
SELECT * FROM people AS p;
```

Use `table` optional parameter of `selAll` method to specify table from which all columns shall be fetched.

```dart
var find = Find("people", alias: 'p').selAll('p');
```

The above statement is equivalent to:

```sql
SELECT p.* FROM people AS p;
```

## Selecting columns by name

Individual columns can be selected using [`sel`][Doc.Find.sel] method.

```dart
var find = Find("people").sel('name').sel('age');
```

The above statement is equivalent to:

```sql
SELECT name, age FROM people;
```

Use `alias` optional parameter of `sel` method to select with what key the column will be returned as in the result.

```dart
var find = Find("people").sel('name', alias: 'n').sel('age', alias: 'a');
```

The above statement is equivalent to:

```sql
SELECT name AS n, age AS a FROM people;
```

The matching rows will be returned as:

```dart
{
  'n': 'Teja',
  'a': 29,
}
```

Use `table` parameter of `sel` method to specify which table the column belongs to:

```dart
var find = Find("people", alias: 'p').sel('name', table: 'p').sel('age', table: 'p');
```

The above statement is equivalent to:

```sql
SELECT p.name, p.age FROM people as p;
```

## Selecting multiple columns with one call

Use [`selMany`][Doc.Find.selMany] method to select multiple columns from a table with a single call.

```dart
var find = Find("people").selMany(['name', 'age']);
```

The above statement is equivalent to:

```sql
SELECT name, age FROM people;
```

Use `table` parameter of `selMany` method to specify which table the column belongs to:

```dart
var find = Find("people", alias: 'p').selMany(['name', 'age'], table: 'p');
```

The above statement is equivalent to:

```sql
SELECT p.name, p.age FROM people as p;
```

# Filtering

`where` method is used to add conditional expression to filter which records will be fetched by the statement.

```dart
final find = Find('person').selAll().where(eq('id', 1));
```

The above statement is equivalent to:

```dart
SELECT * FROM person WHERE id = 1
```

Refer [Conditional expressions][Wiki.Conditional_expression] article to learn how to write conditions for find statement's 'where' clause.

`Find` statement also provides various convenience methods to add where conditions with less code using methods `eq`, `ne`, `gt`, `gtEq`, `ltEq`, `lt`, `like` and `between`. Use `and` and `or` methods to build nested conditional expressions.

# Joining

Use [`innerJoin`][Doc.Find.innerJoin], [`leftJoin`][Doc.Find.leftJoin], [`rightJoin`][Doc.Find.rightJoin], [`fullJoin`][Doc.Find.fullJoin] and [`crossJoin`][Doc.Find.crossJoin] methods to perform inner, left, right, full and cross joins respectively on SELECT statement.

The optional `alias` parameter can be used to provide an alias to the joined table. 

Provide the join condition by using subsequent `joinOn` method.

```dart
final find = Find('people').selAll().selAll('address')
  .innerJoin('address').joinOn(Field('people.id').eqF('address.pid'));
```

The above statement is equivalent to:

```sql
SELECT *, address.* FROM people INNER JOIN address ON people.id = address.pid;
```

Refer [Conditional expressions][Wiki.Conditional_expression] article to learn how to write conditions for join clause.

# Result rows manipulation

## Order / sort

`orderBy` method can be used to order or sort the retrieved rows in a specific order. The optional `ascending` parameter sets if the ordering shall be ascending or descending.

```dart
var find = Find("people").selAll().orderBy('age');
```

The above statement is equivalent to:

```sql
SELECT * FROM people AS p ORDER BY age ASC;
```

`orderByMany` lets you add multiple orderby clauses with one call.

## Limit

`limit` method sets the maximum number of rows returned by the query.

`orderBy` method can be used to order or sort the retrieved rows in a specific order. The optional `ascending` parameter sets if the ordering shall be ascending or descending.

```dart
var find = Find("people").selAll().limit(10);
```

The above statement is equivalent to:

```sql
SELECT * FROM people AS p LIMIT 10;
```

`limit` can be combined with `offset` to obtain effects similar to pagination.

## Offset

`offset` method can be used to skip initial 'n' number of rows from the returned results.

```dart
var find = Find("people").selAll().offset(20);
```

The above statement is equivalent to:

```sql
SELECT * FROM people AS p OFFSET 10;
```

`offset` can be combined with `limit` to obtain effects similar to pagination.

# Executing the find statement

```
Person person = await find.exec(adapter).oneTo(Person.from);
```

[Doc.Find]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find-class.html
[Doc.Find.sel]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/sel.html
[Doc.Find.selAll]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/selAll.html
[Doc.Find.selMany]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/selMany.html
[Doc.Find.innerJoin]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/innerJoin.html
[Doc.Find.leftJoin]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/leftJoin.html
[Doc.Find.rightJoin]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/rightJoin.html
[Doc.Find.fullJoin]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/fullJoin.html
[Doc.Find.crossJoin]: https://pub.dartlang.org/documentation/jaguar_query/latest/query/Find/crossJoin.html

[Wiki.Conditional_expression]: https://github.com/Jaguar-dart/jaguar_orm/wiki/Conditional-expression