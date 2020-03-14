# Endpoint.Feed

A `struct` holding reference to `feed` and `usertags` `Endpoint`s. Requires authentication.

``` swift
struct Feed
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.feed.defaultHeader().locked()
```

## followedStories

Stories tray.

``` swift
let followedStories = base.reels_tray
```

## likes

Liked media.

``` swift
let likes = base.liked.paginating()
```

## timeline

Timeline.

``` swift
let timeline = base.timeline.paginating()
```

## Methods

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

## tagged(with:)

All media matching `tag`.

``` swift
public static func tagged(with tag: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter tag: A `String` holding reference to a valid *\#tag*.
