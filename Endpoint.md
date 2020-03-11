# Endpoint

A `struct` defining all possible `Endpoint`s.

``` swift
@dynamicMemberLookup public struct Endpoint: Hashable
```

## Inheritance

`Hashable`

## Nested Types

[`Endpoint.Archive`](Endpoint_Archive), [`Endpoint.Direct`](Endpoint_Direct), [`Endpoint.Feed`](Endpoint_Feed), [`Endpoint.Friendship`](Endpoint_Friendship), [`Endpoint.Method`](Endpoint_Method), [`Endpoint.User`](Endpoint_User)

## Enumeration Cases

## default

Automatic. `.post` when a body is set, `.get` otherwise.

``` swift
case default
```

## get

GET.

``` swift
case get
```

## post

POST.

``` swift
case post
```

## Initializers

## init(components:)

Init.

``` swift
public init(components: [String])
```

### Parameters

  - components: A `Collection` of `String`s, forming a valid `https` address, when joined together using `/`.

## init(url:)

Init.

``` swift
public init(url: URL)
```

  - parameter url: A `URL`.

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.direct_v2.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.friendships.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.archive.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.users.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.feed.defaultHeaderFields()
```

## followedStories

Stories tray.

``` swift
let followedStories = base.reels_tray
```

## generic

An `Endpoint` pointing to the Instagram homepage.

``` swift
var generic: Endpoint
```

## likes

Liked media.

``` swift
let likes = base.liked
```

## request

Compute the `URLRequest`.

``` swift
var request: URLRequest?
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

## version1

An `Endpoint` pointing to `api/v1`.

``` swift
var version1: Endpoint
```

## version2

An `Endpoint`pointing to `api/v2`.

``` swift
var version2: Endpoint
```

## Methods

## all(matching:)

All user matching `query`.

``` swift
public static func all(matching query: String) -> Endpoint
```

  - parameter query: A `String` holding reference to a valid user query.

## body(\_:)

Append `body`. Empty `self.body` if `nil`.

``` swift
public func body(_ body: [String: String]?) -> Endpoint
```

## body(key:value:)

Append to `body`.

``` swift
public func body(key: String, value: String?) -> Endpoint
```

## defaultHeaderFields()

Append default `headerFields`.

``` swift
public func defaultHeaderFields() -> Endpoint
```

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

## headerFields(\_:)

Append `headerFields`. Empty `self.headerFields` if `nil`.

``` swift
public func headerFields(_ headerFields: [String: String]?) -> Endpoint
```

## method(\_:)

Set `method`.

``` swift
public func method(_ method: Method) -> Endpoint
```

  - parameter method: A `Method` value.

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

## query(\_:)

Append `queries`. Empty `self.queries` if `nil`.

``` swift
public func query(_ queries: [String: String]?) -> Endpoint
```

## query(key:value:)

Append to `queries`.

``` swift
public func query(key: String, value: String?) -> Endpoint
```

## resolve(using:)

Resolve starting from a given `body`.

``` swift
internal func resolve(using body: Data?) -> String
```

  - parameter body: An optional `Data` holding the body of the request.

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

## wrap(\_:)

Append `item`.

``` swift
public func wrap<Item>(_ item: Item) -> Endpoint where Item: CustomStringConvertible
```

## wrap(\_:)

Append `item`.

``` swift
public func wrap<Item>(_ item: Item) -> Endpoint where Item: LosslessStringConvertible
```
