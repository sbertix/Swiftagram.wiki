# Requester

A `class` used to perform `Request`s.

``` swift
public final class Requester
```

## Nested Types

[`Requester.Configuration`](Requester_Configuration), [`Requester.Queue`](Requester_Queue), [`Requester.Task`](Requester_Task)

## Nested Type Aliases

## Response

A `tuple` holding reference to responses.

``` swift
public typealias Response<Type> = (data: Type, response: HTTPURLResponse?)
```

## Enumeration Cases

## current

The current `DispatchQueue`.

``` swift
case current
```

## global

The global `DispatchQueue` matching quality of service.

``` swift
case global(qos: DispatchQoS.QoSClass)
```

## main

`DispatchQueue.main`

``` swift
case main
```

## Initializers

## init(configuration:)

Init.

``` swift
public init(configuration: Configuration = .default)
```

  - parameter configuration: A valid `Configuration`.

## init(request:)

Init.

``` swift
public init(request: Request)
```

  - parameter request: A valid `Request`.

## Properties

## \`default\`

The default implementation for `Configuration`.

``` swift
let `default` = Configuration(sessionConfiguration: .default,
                                                    requestQueue: .current,
                                                    mapQueue: .global(qos: .userInitiated),
                                                    responseQueue: .main)
```

## \`default\`

A shared instance of `Requester` using `URLSession.shared`.

``` swift
let `default` = Requester()
```

## configuration

A `Configuration`. Defaults to `.default`.

``` swift
var configuration: Configuration
```

## identifier

A `String` representing the current `hashValue`.

``` swift
var identifier: String = UUID().uuidString
```

## mapQueue

A valid `Queue` in which to perform a `Completion`'s `Data` manipulation.

``` swift
var mapQueue: Queue
```

## request

An associated `Request`.

``` swift
var request: Request
```

## requestQueue

A valid `Queue` in which to perform requests.

``` swift
var requestQueue: Queue
```

## responseQueue

A valid `Queue` in which to deliver responses.

``` swift
var responseQueue: Queue
```

## session

Return an associated `URLSession`.

``` swift
var session: URLSession
```

## sessionConfiguration

A `URLSessionConfiguration`.

``` swift
var sessionConfiguration: URLSessionConfiguration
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

## handle(\_:)

Perform `block` on the correct `DispatchQueue`.

``` swift
internal func handle(_ work: @escaping () -> Void)
```

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```
