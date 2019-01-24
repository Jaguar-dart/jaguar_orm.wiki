The most common case of conditional expression is comparing against a column/field in the table.

Note: Jaguar ORM generates `Field` elements in the bean for all columns in the table.

Lets consider the following two fields:

```dart
final name = StringField('name');
final age= IntField('age');
```

## Comparison operators  
```dart
// Retrieve all rows where age is greater than 25
Find('people').selAll().where(age > 25);

// Retrieve all rows where age is greater than or equal to 25
Find('people').selAll().where(age >= 25);  

// Retrieve all rows where age is less than 25
Find('people').selAll().where(age < 25);

// Retrieve all rows where age is less than or equal to 25
Find('people').selAll().where(age <= 25);
```

Alternatively, `gt`, `gtEq`, `lt` and `ltEq` methods can be used.

## Equality operators  
Dart does not allow `==` and `!=` operators. So we have to use `eq` and `eq` methods:

```dart
// Retrieve all rows where age is greater than 25
Find('people').selAll().where(name.eq('Teja'));

// Retrieve all rows where age is greater than or equal to 25
Find('people').selAll().where(name.eq('Harry'));
```

## Like (%) operator    
```dart
Find('people').selAll().where(name % 'Harry%');
```

Alternatively, `like` method can be used.

## Between operator

> TODO

# Nested conditions

`&` and `|` operators can be used to build nested conditions.

## Like (%) operator    
```dart
Find('people').selAll().where((firstName.eq('Harry') | lastName.eq('Harry')) & age > 25);
```

# Conditions against other fields

`Field` provides 