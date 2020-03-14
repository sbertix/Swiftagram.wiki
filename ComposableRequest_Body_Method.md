# ComposableRequest.Body.Method

An `enum` representing a `URLRequest` allowed `httpMethod`s.

``` swift
public enum Method
```

## Inheritance

`Hashable`

## Enumeration Cases

## default

`GET` when no `body` is set, `POST` otherwise.

``` swift
case default
```

## get

`GET`.

``` swift
case get
```

## post

`POST`

``` swift
case post
```

## Initializers

## init(url:method:body:headerFields:)

Init.

``` swift
public init(url: URL, method: Method = .default, body: Body? = nil, headerFields: [String: String] = [:])
```

### Parameters

  - url: A valid `URL`.
  - method: A valid `Method`. Defaults to `.default`.
  - body: A valid optional `Body`. Defaults to `nil`.
  - headerFields: A valid `Dictionary` of `String`s. Defaults to `[:]`.

## Properties

## body

A valid `Body`.

``` swift
var body: Body?
```

## components

A valid `URLComponents` item.

``` swift
var components: URLComponents
```

## headerFields

A valid `Dictionary` of `String`s referencing the request header fields.

``` swift
var headerFields: [String: String]
```

## method

A valid `Method`.

``` swift
var method: Method
```

## Methods

## append(\_:)

Append `pathComponent`.

``` swift
public func append(_ pathComponent: String) -> ComposableRequest
```

  - parameter pathComponent: A `String` representing a path component.

## body(\_:)

Append to `ComposableRequest.Body.parameters`. Empty `body` if `nil`.

``` swift
public func body(_ parameters: [String: String?]?) -> ComposableRequest
```

  - parameter parameters: An optional `Dictionary` of  option`String`s.

## body(\_:)

Set `body`.

``` swift
public func body(_ body: ComposableRequest.Body) -> ComposableRequest
```

  - parameter body: A valid `ComposableRequest.Body`.

## header(\_:)

Append to `headerFields`. Empty `headerFields` if `nil`.

``` swift
public func header(_ fields: [String: String?]?) -> ComposableRequest
```

  - parameter fields: An optional `Dictionary` of  option`String`s.

## method(\_:)

Set `method`.

``` swift
public func method(_ method: ComposableRequest.Method) -> ComposableRequest
```

  - parameter method: A `ComposableRequest.Method` value.

## query(\_:)

Append to `queryItems`. Empty `queryItems` if `nil`.

``` swift
public func query(_ items: [String: String?]?) -> ComposableRequest
```

  - parameter method: A `ComposableRequest.Method` value.

## request()

Compute the `URLRequest`.

``` swift
public func request() -> URLRequest?
```

### Returns

An optional `URLRequest`.

## unlock(\_:with:)

Update as the `Unlockable` was unloacked.

``` swift
public static func unlock(_ unlockable: Locked<ComposableRequest>, with secret: Secret) -> ComposableRequest
```

> Warning: Do not call directly.

### Parameters

  - unlockable: A valid `Unlockable`.
  - secret: A valid `Secret`.
