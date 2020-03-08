# Endpoint.Method

An `enum` holding reference to a `Request`'s `Method`.

``` swift
public enum Method
```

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

  - parameter components: A `Collection` of `String`s, forming a valid `https` address, when joined together using `/`.

## init(url:)

Init.

``` swift
public init(url: URL)
```

  - parameter url: A `URL`.

## Properties

## generic

An `Endpoint` pointing to the Instagram homepage.

``` swift
var generic: Endpoint
```

## request

Compute the `URLRequest`.

``` swift
var request: URLRequest?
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
