[`Remove`](https://pub.dartlang.org/documentation/jaguar_query/latest/query/Remove-class.html) statement builder is used to remove records from a table. The table from which the records shall be removed is provided during construction of the statement.

```dart
final st = Remove('person');
```

# Filtering

`where` method is used to specify conditional expression to filter which records will be removed by the statement.

```dart
final st = Remove('person').where(eq('id', 1));
```

The above statement is equivalent to:

```dart
DELETE FROM person WHERE id = 1;
```

Refer [Conditional expressions][Wiki.Conditional_expression] article to learn how to write conditions for Remove statement's 'where' clause.

`Remove` statement also provides various convenience methods to add where conditions with less code using methods `eq`, `ne`, `gt`, `gtEq`, `ltEq`, `lt`, `like` and `between`. Use `and` and `or` methods to build nested conditional expressions.

# Executing the statement

```dart
final st = Remove('person').where(eq('id', 1));

await st.exec(adapter);
```

[Wiki.Conditional_expression]: https://github.com/Jaguar-dart/jaguar_orm/wiki/Conditional-expression