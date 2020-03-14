# Singular

A `protocol` defining a single expected `Response`, opposed to `Paginatable`.

``` swift
public protocol Singular: Expecting
```

## Inheritance

[`Expecting`](Expecting)

## Conforming Types

[`ComposableRequest`](ComposableRequest)

## Requirements

## expecting(\_:)

Wrap a new `Expected` value.

``` swift
func expecting<Response: DataMappable>(_ response: Response.Type) -> Expected<Self, Response>
```

  - parameter response: A concrete `DataMappable` type.
