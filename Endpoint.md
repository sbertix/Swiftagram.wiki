# Endpoint

A `struct` defining all possible `Endpoint`s.

``` swift
public struct Endpoint
```

## Nested Types

[`Endpoint.Archive`](Endpoint_Archive), [`Endpoint.Direct`](Endpoint_Direct), [`Endpoint.Discover`](Endpoint_Discover), [`Endpoint.Feed`](Endpoint_Feed), [`Endpoint.Friendship`](Endpoint_Friendship), [`Endpoint.Media`](Endpoint_Media), [`Endpoint.User`](Endpoint_User)

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.media.defaultHeader().locked()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.friendships.defaultHeader().locked()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.direct_v2.defaultHeader().locked()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.archive.defaultHeader().locked()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.users.defaultHeader().locked()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.feed.defaultHeader().locked()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.discover.defaultHeader().locked()
```

## blocked

A list of all profiles blocked by the user.

``` swift
let blocked = base.blocked_list
```

## explore

The explore feed.

``` swift
let explore = base.explore.paginating()
```

## followedStories

Stories tray.

``` swift
let followedStories = base.reels_tray
```

## generic

An `Endpoint` pointing to the Instagram homepage.

``` swift
var generic: ComposableRequest
```

## likes

Liked media.

``` swift
let likes = base.liked.paginating()
```

## rankedRecipients

Top ranked recipients.

``` swift
let rankedRecipients = base.ranked_recipients
```

## stories

Archived stories.

``` swift
let stories = base.reel.day_shells.paginating()
```

## threads

All threads.

``` swift
let threads = base.inbox.paginating(key: "cursor", initial: nil) { try? $0.get().oldestCursor.string() }
```

## timeline

Timeline.

``` swift
let timeline = base.timeline.paginating()
```

## version1

An `Endpoint` pointing to `api/v1`.

``` swift
var version1: ComposableRequest
```

## version2

An `Endpoint`pointing to `api/v2`.

``` swift
var version2: ComposableRequest
```

## Methods

## all(matching:)

All user matching `query`.

``` swift
public static func all(matching query: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter query: A `String` holding reference to a valid user query.

## comments(for:)

A list of all comments the media matching `identifier`.

``` swift
public static func comments(for identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.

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

## likers(for:)

A list of all users liking the media matching `identifier`.

``` swift
public static func likers(for identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.

## permalink(for:)

The permalinkg for the media matching `identifier`.

``` swift
public static func permalink(for identifier: String) -> Locked<ComposableRequest>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.

## posts(by:)

All posts for user matching `identifier`.

``` swift
public static func posts(by identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## posts(including:)

All posts a user matching `identifier` is tagged in.

``` swift
public static func posts(including identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## stories(by:)

All available stories for user matching `identifier`.

``` swift
public static func stories(by identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## summary(for:)

A user matching `identifier`'s info.

``` swift
public static func summary(for identifier: String) -> Locked<ComposableRequest>
```

  - parameter identifier: A `String` holding reference to a valid user identifier.

## summary(for:)

A media matching `identifier`'s info.

``` swift
public static func summary(for identifier: String) -> Locked<ComposableRequest>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.

## tagged(with:)

All media matching `tag`.

``` swift
public static func tagged(with tag: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter tag: A `String` holding reference to a valid *\#tag*.

## thread(matching:)

A thread matching `identifier`.

``` swift
public static func thread(matching identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid thread identifier.
