# Composable

A `protocol` representing a composable `URLRequest`.

``` swift
@dynamicMemberLookup public protocol Composable
```

## Conforming Types

[`WrappedComposable`](WrappedComposable)

## Requirements

## append(\_:)

Append `pathComponent`.

``` swift
func append<PathComponent: CustomStringConvertible>(_ pathComponent: PathComponent) -> Self
```

  - parameter pathComponent: A `CustomStringConvertible` representing a path component.

## body(\_:value:)

Append to `ComposableRequest.Body.parameters`.

``` swift
func body(_ key: String, value: String?) -> Self
```

### Parameters

  - key: A `String`.
  - value: An optional `String`.

## defaultHeader()

Append to `headerFields`.

``` swift
func defaultHeader() -> Self
```

## header(\_:value:)

Append to `headerFields`.

``` swift
func header(_ key: String, value: String?) -> Self
```

### Parameters

  - key: A `String`.
  - value: An optional `String`.

## query(\_:)

Set `queryItems`.

``` swift
func query(_ items: [URLQueryItem]) -> Self
```

  - parameter items: An `Array` of `URLQueryItem`s.

## query(\_:value:)

Append to `queryItems`.

``` swift
func query(_ key: String, value: String?) -> Self
```

### Parameters

  - key: A `String` representing a `URLQueryItem.name`.
  - value: An optional `String` representing a `URLQueryItem.value`.

## subscript(dynamicMember:)

Append `pathComponent`.

``` swift
subscript(dynamicMember pathComponent: String) -> Self
```

  - parameter pathComponent: A `String` representing a path component.
