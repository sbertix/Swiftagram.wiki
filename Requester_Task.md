# Requester.Task

A `struct` holding reference to a specific `Request`.

``` swift
final class Task: Hashable
```

## Inheritance

`Hashable`

## Nested Type Aliases

## Response

A `tuple` holding reference to responses.

``` swift
public typealias Response<Type> = (data: Type, response: HTTPURLResponse?)
```

## Initializers

## init(request:)

Init.

``` swift
public init(request: Request)
```

  - parameter request: A valid `Request`.

## Properties

## identifier

A `String` representing the current `hashValue`.

``` swift
var identifier: String = UUID().uuidString
```

## request

An associated `Request`.

``` swift
var request: Request
```

## startedAt

A `Date` indicating when the `Request` was first resumed.

``` swift
var startedAt: Date = .init()
```

## Methods

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Task, rhs: Task) -> Bool
```

## cancel()

Cancel the current request.

``` swift
public func cancel()
```

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```
