# ComposableRequest

A `struct` representing a composable `URLRequest`.

``` swift
@dynamicMemberLookup public struct ComposableRequest: Hashable, Singular
```

## Inheritance

`Hashable`, [`Singular`](Singular)

## Nested Types

[`ComposableRequest.Body`](ComposableRequest_Body)

## Nested Type Aliases

## Response

`ComposableRequest` defaults to `Response`.

``` swift
public typealias Response = Swiftagram.Response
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
