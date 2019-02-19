One to one relationship maps one record in a table to another record in referred table.

In Jaguar, one-to-one mapping is performed using [`HasOne`][HasOne] and [`BelongsTo`][BelongsTo] annotations. Let us take an user-address example. Each user has an address.

# How to

## Parent model

The linked field in the parent model is annotated with `HasOne` annotation. In this case, User is linked to Address using the `address` field. `HasOne` takes the bean of the referred table as the argument. In this case, `AddressBean`

```dart
class User {
  @PrimaryKey(length: 50)
  String id;

  @Column(length: 50)
  String name;

  @HasOne(AddressBean)
  Address address;

  User({this.id, this.name, this.address});
}
```

## Referred table

The foreign key in the referred table should be annotated by `BelongsTo` annotation. In this case, `userId` is the foreign key that is used to link a user to the address by user's id. `BelongsTo` annotation takes the bean of the parent table as the argument. In this case, `UserBean`

```dart
class Address {
  @PrimaryKey(length: 50)
  String id;

  @Column(length: 150)
  String street;

  @BelongsTo(UserBean)
  String userId;

  Address({this.id, this.street, this.userId});
}
```

## Beans

Templates for `UserBean` and `AddressBean` should be written with members `AddressBean addressBean` and `UserBean userBean` respectively. The generated bean logic will use these fields to perform operation on the linked tables.

```dart
@GenBean()
class UserBean extends Bean<User> with _UserBean {
  UserBean(Adapter adapter)
      : addressBean = AddressBean(adapter),
        super(adapter);

  final AddressBean addressBean;

  String get tableName => 'oto_simple_user';
}

@GenBean()
class AddressBean extends Bean<Address> with _AddressBean {
  UserBean _userBean;
  UserBean get userBean => _userBean ??= UserBean(adapter);

  AddressBean(Adapter adapter) : super(adapter);

  String get tableName => 'oto_simple_address';
}
```

# Usage

Besides usual CRUD operations, for models with one-to-one relations, Jaguar generates following logic:

1. Cascaded inserts and upserts
2. Cascaded deletes
3. Cascaded updates
4. Auto preload child field
5. Manual preload child field
6. Find parent by child instance

## Cascaded inserts and upserts

> TODO

## Cascaded deletes

> TODO

## Cascaded updates

> TODO

## Auto preload child field

> TODO

## Manual preload child field

> TODO

## Find parent by child instance

> TODO