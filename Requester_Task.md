# Requester.Task

A `class` holding reference to an endpoint fetching, pausable and cancellable, task.

``` swift
final class Task: Hashable
```

## Inheritance

`Hashable`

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

## Initializers

## init(endpoint:requester:next:)

Init.

``` swift
internal init(endpoint: Endpoint, requester: Requester = .default, next: @escaping (Result<Data>) -> Endpoint?)
```

### Parameters

  - endpoint: The originating `Endpoint`.
  - requester: A valid `Requester`. Defaults to `.default`.
  - next: A block outputting the last response and requesting the following `Endpoint`. `nil` to stop.

## Properties

## current

The current `Endpoint`.

``` swift
var current: Endpoint?
```

## identifier

The task identifier.

``` swift
var identifier = UUID().uuidString
```

## next

A block requesting the next `Endpoint`.

``` swift
var next: (Result<Data>) -> Endpoint?
```

## originating

The originating `Endpoint`.

``` swift
let originating: Endpoint
```

## requester

A weak reference to the `Requester`.

``` swift
var requester: Requester?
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
@discardableResult public func resume() -> Bool
```

### Returns

`true` if there are no active tasks, `Endpoint` was valid and `requester` was not deallocated, `false` otherwise.
