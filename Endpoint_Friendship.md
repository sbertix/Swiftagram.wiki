# Endpoint.Friendship

A `struct` holding reference to `friendships` `Endpoint`s. Requires authentication.

``` swift
struct Friendship
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.friendships.defaultHeader().locked()
```

## Methods

## followed(by:)

A list of users followed by the user matching `identifier`.

``` swift
public static func followed(by identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

> Note: This is equal to the user's **following**.

## following(\_:)

A list of users following the user matching `identifier`.

``` swift
public static func following(_ identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

> Note: This is equal to the user's **followers**.

## friendship(with:)

The current friendship status between the authenticated user and the one matching `identifier`.

``` swift
public static func friendship(with identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.
