# Endpoint

``` swift
@dynamicMemberLookup public struct Endpoint: Hashable
```

## Inheritance

`Hashable`

## Nested Types

[`Endpoint.Archive`](Endpoint_Archive), [`Endpoint.Direct`](Endpoint_Direct), [`Endpoint.Feed`](Endpoint_Feed), [`Endpoint.Friendship`](Endpoint_Friendship), [`Endpoint.Method`](Endpoint_Method), [`Endpoint.User`](Endpoint_User)

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.friendships.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.feed.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.archive.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.direct_v2.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.users.defaultHeaderFields()
```

## followedStories

Stories tray.

``` swift
let followedStories = base.reels_tray
```

## likes

Liked media.

``` swift
let likes = base.liked
```

## stories

Archived stories.

``` swift
let stories = base.reel.day_shells
```

## threads

All threads.

``` swift
let threads = base.reel.inbox
```

## timeline

Timeline.

``` swift
let timeline = base.timeline
```

## Methods

## all(matching:)

All user matching `query`.

``` swift
public static func all(matching query: String) -> Endpoint
```

  - parameter query: A `String` holding reference to a valid user query.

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

## posts(by:)

All posts for user matching `identifier`.

``` swift
public static func posts(by identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## posts(including:)

All posts a user matching `identifier` is tagged in.

``` swift
public static func posts(including identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## stories(by:)

All available stories for user matching `identifier`.

``` swift
public static func stories(by identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## summary(for:)

A user matching `identifier`'s info.

``` swift
public static func summary(for identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## tagged(with:)

All media matching `tag`.

``` swift
public static func tagged(with tag: String) -> Endpoint
```

  - parameter tag: A `String` holding reference to a valid *\#tag*.

## thread(matching:)

A thread matching `identifier`.

``` swift
public static func thread(matching identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid thread identifier.
