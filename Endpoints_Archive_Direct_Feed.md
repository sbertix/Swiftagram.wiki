# Endpoints.Archive.Direct.Feed

A `struct` holding reference to `feed` and `usertags` `Endpoint`s. Requires authentication.

``` swift
public struct Feed
```

## Nested Types

[`Endpoints.Archive.Direct.Feed.Friendship`](Endpoints_Archive_Direct_Feed_Friendship)

## Properties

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

## timeline

Timeline.

``` swift
let timeline = base.timeline
```

## Methods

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

## tagged(with:)

All media matching `tag`.

``` swift
public static func tagged(with tag: String) -> Endpoint
```

  - parameter tag: A `String` holding reference to a valid *\#tag*.
