# Endpoints.Archive.Direct.Feed.Friendship

A `struct` holding reference to `friendships` `Endpoint`s. Requires authentication.

``` swift
public struct Friendship
```

## Nested Types

[`Endpoints.Archive.Direct.Feed.Friendship.User`](Endpoints_Archive_Direct_Feed_Friendship_User)

## Methods

## followed(by:)

A list of users followed by the user matching `identifier`.

``` swift
public static func followed(by identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

> Note: This is equal to the user's **following**.

## following(\_:)

A list of users following the user matching `identifier`.

``` swift
public static func following(_ identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

> Note: This is equal to the user's **followers**.

## friendship(with:)

The current friendship status between the authenticated user and the one matching `identifier`.

``` swift
public static func friendship(with identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid user identifier.
