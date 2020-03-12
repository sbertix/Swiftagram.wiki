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
let base = Endpoint.version1.archive.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.feed.defaultHeaderFields()
```

## base

The base endpoint.

``` swift
let base = Endpoint.version1.users.defaultHeaderFields()
```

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

## authenticating(with:)

Append `headerFields` for `secret`.

``` swift
public func authenticating(with secret: Secret) -> Endpoint
```

  - parameter secret: A valid `Secret`.

## body(\_:)

Append `body`. Empty `self.body` if `nil`.

``` swift
public func body(_ body: [String: String?]?) -> Endpoint
```

## body(key:value:)

Append to `body`.

``` swift
public func body(key: String, value: String?) -> Endpoint
```

## cycleTask(\_:key:initial:next:by:onChange:)

Prepare a pagination `Requester.Task`.

``` swift
func cycleTask<Response>(_ response: Response.Type, key: String = "max_id", initial: String? = nil, next: @escaping (Result<Response, Error>) -> String?, by requester: Requester = .default, onChange: @escaping (Result<Response, Error>) -> Void) -> Requester.Task where Response: DataMappable
```

### Parameters

  - response: A `DataMappable` type.
  - key: A `String` representing the url query item name. Defaults to `max_id`.
  - initial: An optional `String` representing the url query item value for the first request. Defaults to `nil`.
  - next: A block accepting a `Response` and returning the query item value for the next page. `nil` to stop paginating.
  - requester: A `Requester`. Defaults to `.default`.
  - onChange: A block accepting a `DataMappable` and returning the next max id value.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## cycleTask(decodable:key:initial:next:by:onChange:)

Prepare a pagination `Requester.Task`.

``` swift
func cycleTask<Response>(decodable response: Response.Type, key: String = "max_id", initial: String? = nil, next: @escaping (Result<Response, Error>) -> String?, by requester: Requester = .default, onChange: @escaping (Result<Response, Error>) -> Void) -> Requester.Task where Response: Decodable
```

### Parameters

  - response: A `Decodable` type.
  - key: A `String` representing the url query item name. Defaults to `max_id`.
  - initial: An optional `String` representing the url query item value for the first request. Defaults to `nil`.
  - next: A block accepting a `Response` and returning the query item value for the next page. `nil` to stop paginating.
  - requester: A `Requester`. Defaults to `.default`.
  - onChange: A block accepting a `DataMappable` and returning the next max id value.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## cycleTask(key:initial:next:by:onChange:)

Prepare a pagination `Requester.Task`.

``` swift
func cycleTask(key: String = "max_id", initial: String? = nil, next: @escaping (Result<Response, Error>) -> String?, by requester: Requester = .default, onChange: @escaping (Result<Response, Error>) -> Void) -> Requester.Task
```

### Parameters

  - key: A `String` representing the url query item name. Defaults to `max_id`.
  - initial: An optional `String` representing the url query item value for the first request. Defaults to `nil`.
  - next: A block accepting a `Response` and returning the query item value for the next page. `nil` to stop paginating.
  - requester: A `Requester`. Defaults to `.default`.
  - onChange: A block accepting a `DataMappable` and returning the next max id value.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## debugTask(\_:by:onComplete:)

Prepare the `Requester.Task`.

``` swift
func debugTask<Response>(_ response: Response.Type, by requester: Requester = .default, onComplete: @escaping (Requester.Task.Result<Response>) -> Void) -> Requester.Task where Response: DataMappable
```

### Parameters

  - response: A `DataMappable` type.
  - requester: A `Requester`. Defaults to `.default`.
  - onComplete: A block accepting a `DataMappable`.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## debugTask(by:onComplete:)

Prepare the `Requester.Task`.

``` swift
func debugTask(by requester: Requester = .default, onComplete: @escaping (Requester.Task.Result<Response>) -> Void) -> Requester.Task
```

### Parameters

  - requester: A `Requester`. Defaults to `.default`.
  - onComplete: A block accepting a `DataMappable`.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## debugTask(decodable:by:onComplete:)

Prepare the `Requester.Task`.

``` swift
func debugTask<Response>(decodable response: Response.Type, by requester: Requester = .default, onComplete: @escaping (Requester.Task.Result<Response>) -> Void) -> Requester.Task where Response: Decodable
```

### Parameters

  - responser: A `Decodable` type.
  - requester: A `Requester`. Defaults to `.default`.
  - onComplete: A block accepting a `DataMappable`.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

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

## publish()

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Return a `Response` publisher.

``` swift
func publish() -> EndpointPublisher<Response>
```

</dd>
</dl>

## publish(response:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Return a `Response` publisher.

``` swift
func publish<Response: DataMappable>(response: Response.Type) -> EndpointPublisher<Response>
```

  - parameter response: A `DataMappable` concrete type.

</dd>
</dl>

## query(\_:)

Append `queries`. Empty `self.queries` if `nil`.

``` swift
public func query(_ queries: [String: String?]?) -> Endpoint
```

## query(key:value:)

Append to `queries`.

``` swift
public func query(key: String, value: String?) -> Endpoint
```

## request()

Compute the `URLRequest`.

``` swift
public func request() -> URLRequest?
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

## task(\_:by:onComplete:)

Prepare the `Requester.Task`.

``` swift
func task<Response>(_ response: Response.Type, by requester: Requester = .default, onComplete: @escaping (Result<Response, Error>) -> Void) -> Requester.Task where Response: DataMappable
```

### Parameters

  - response: A `DataMappable` type.
  - requester: A `Requester`. Defaults to `.default`.
  - onComplete: A block accepting a `DataMappable`.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## task(by:onComplete:)

Prepare the `Requester.Task`.

``` swift
func task(by requester: Requester = .default, onComplete: @escaping (Result<Response, Error>) -> Void) -> Requester.Task
```

### Parameters

  - requester: A `Requester`. Defaults to `.default`.
  - onComplete: A block accepting a `DataMappable`.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## task(decodable:by:onComplete:)

Prepare the `Requester.Task`.

``` swift
func task<Response>(decodable response: Response.Type, by requester: Requester = .default, onComplete: @escaping (Result<Response, Error>) -> Void) -> Requester.Task where Response: Decodable
```

### Parameters

  - responser: A `Decodable` type.
  - requester: A `Requester`. Defaults to `.default`.
  - onComplete: A block accepting a `DataMappable`.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## thread(matching:)

A thread matching `identifier`.

``` swift
public static func thread(matching identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid thread identifier.

## wrap(\_:)

Append `item`.

``` swift
public func wrap<Item>(_ item: Item) -> Endpoint where Item: LosslessStringConvertible
```

## wrap(\_:)

Append `item`.

``` swift
public func wrap<Item>(_ item: Item) -> Endpoint where Item: CustomStringConvertible
```
