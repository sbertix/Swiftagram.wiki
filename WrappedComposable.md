# WrappedComposable

A `protocol` representing an item holding a reference to a composable `URLRequest`.

``` swift
public protocol WrappedComposable: Composable
```

## Inheritance

[`Composable`](Composable)

## Requirements

## append(\_:)

Append `pathComponent`.

``` swift
func append(_ pathComponent: String) -> Self
```

  - parameter pathComponent: A `String` representing a path component.

## body(\_:)

Append to `ComposableRequest.Body.parameters`. Empty `body` if `nil`.

``` swift
func body(_ parameters: [String: String?]?) -> Self
```

  - parameter parameters: An optional `Dictionary` of  option`String`s.

## body(\_:)

Set `body`.

``` swift
func body(_ body: ComposableRequest.Body) -> Self
```

  - parameter body: A valid `ComposableRequest.Body`.

## header(\_:)

Append to `headerFields`. Empty `headerFields` if `nil`.

``` swift
func header(_ fields: [String: String?]?) -> Self
```

  - parameter fields: An optional `Dictionary` of  option`String`s.

## method(\_:)

Set `method`.

``` swift
func method(_ method: ComposableRequest.Method) -> Self
```

  - parameter method: A `ComposableRequest.Method` value.

## query(\_:)

Append to `queryItems`. Empty `queryItems` if `nil`.

``` swift
func query(_ items: [String: String?]?) -> Self
```

  - parameter method: A `ComposableRequest.Method` value.
