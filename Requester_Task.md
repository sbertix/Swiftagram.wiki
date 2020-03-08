# Requester.Task

A `struct` holding reference to a specific `Request`.

``` swift
public struct Task: Hashable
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

## init(configuration:)

Init.

``` swift
public init(configuration: URLSessionConfiguration = .default)
```

## init(request:)

Init.

``` swift
public init(request: Request)
```

  - parameter request: A valid `Request`.

## Properties

## \`default\`

A shared instance of `Requester` using `URLSession.shared`.

``` swift
let `default` = Requester()
```

## configuration

A `URLSessionConfiguration`.

``` swift
var configuration: URLSessionConfiguration
```

## request

An associated `Request`.

``` swift
var request: Request
```

## session

A `URLSession` to use for requests. Defaults to `.shared`.

``` swift
var session: URLSession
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
