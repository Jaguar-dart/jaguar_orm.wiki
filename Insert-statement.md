`Insert` statement builder can be used to insert records into a table. The table to be inserted into is provided during construction of the Insert statement.

```dart
final insert = Insert('person');
```

Use `setValue` method to set a column in the record.

```dart
final insert = Insert('person').setValue('age', 29);
```

Use `setValues` method to set multiple columns with a single call.

```dart
final insert = Insert('person').setValues({
  'name': 'Teja',
  'age': 29,
});
```

The above statement is equivalent to:

```sql
INSERT INTO person (name, age) VALUES ('Teja', 29);
```

> TODO