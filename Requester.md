# Requester

A `class` used to perform `Request`s.

``` swift
public final class Requester
```

## Nested Types

[`Requester.Configuration`](Requester_Configuration), [`Requester.Error`](Requester_Error), [`Requester.Queue`](Requester_Queue), [`Requester.Task`](Requester_Task)

## Nested Type Aliases

## Response

The response.

``` swift
public typealias Response<Data> = (data: Data, response: HTTPURLResponse?)
```

## Result

The result.

``` swift
public typealias Result<Data> = Swift.Result<Response<Data>, Swift.Error>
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

## invalidData

Invalid `Data`.

``` swift
case invalidData
```

## invalidEndpoint

Invalid `URL`.

``` swift
case invalidEndpoint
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

## init(endpoint:requester:next:)

Init.

``` swift
internal init(endpoint: (Composable & Requestable), requester: Requester = .default, next: @escaping (Result<Data>) -> (Composable & Requestable)?)
```

### Parameters

  - endpoint: The originating `ComposableRequest`.
  - requester: A valid `Requester`. Defaults to `.default`.
  - next: A block outputting the last response and requesting the following `Endpoint`. `nil` to stop.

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

## current

The current `Endpoint`.

``` swift
var current: (Composable & Requestable)?
```

## identifier

The task identifier.

``` swift
var identifier = UUID().uuidString
```

## mapQueue

A valid `Queue` in which to perform a `Completion`'s `Data` manipulation.

``` swift
var mapQueue: Queue
```

## next

A block requesting the next `Endpoint`.

``` swift
var next: (Result<Data>) -> (Composable & Requestable)?
```

## originating

The originating `Endpoint`.

``` swift
let originating: Composable & Requestable
```

## requestQueue

A valid `Queue` in which to perform requests.

``` swift
var requestQueue: Queue
```

## requester

A weak reference to the `Requester`.

``` swift
var requester: Requester?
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

## sessionTask

The current `URLSessionDataTask`.

``` swift
var sessionTask: URLSessionDataTask?
```

## Methods

## \==(lhs:rhs:)

Conform to equatable.

``` swift
public static func ==(lhs: Task, rhs: Task) -> Bool
```

## cancel()

Cancel the current and all future requests.

``` swift
public func cancel()
```

## fetch(using:configuration:)

Fetch using a given `session`.

``` swift
internal func fetch(using session: URLSession, configuration: Requester.Configuration)
```

### Parameters

  - session: A `URLSession`.
  - configuration: A `Requester.Configuration`.

## handle(\_:)

Perform `block` on the correct `DispatchQueue`.

``` swift
internal func handle(_ work: @escaping () -> Void)
```

## hash(into:)

Conform to hashable.

``` swift
public func hash(into hasher: inout Hasher)
```

## pause()

Cancel the current request.

``` swift
public func pause()
```

## resume()

Fetch the `current` endpoint.

``` swift
@discardableResult public func resume() -> Task?
```

### Returns

`self` if there are no active tasks, `Endpoint` was valid and `requester` was not deallocated, `nil` otherwise.
