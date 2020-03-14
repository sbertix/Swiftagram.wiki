# Endpoint.User

A `struct` holding reference to `users` `Endpoint`s. Requires authentication.

``` swift
struct User
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.users.defaultHeader().locked()
```

## blocked

A list of all profiles blocked by the user.

``` swift
let blocked = base.blocked_list
```

## Methods

## all(matching:)

All user matching `query`.

``` swift
public static func all(matching query: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter query: A `String` holding reference to a valid user query.

## summary(for:)

A user matching `identifier`'s info.

``` swift
public static func summary(for identifier: String) -> Locked<ComposableRequest>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.
