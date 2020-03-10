# Request

A `class` binding a specific Instagram endpoint to an `Account`.

``` swift
public final class Request
```

## Nested Types

[`Request.Error`](Request_Error), [`Request.RequestSubscription.RequestPublisher`](Request_RequestSubscription_RequestPublisher), [`Request.RequestSubscription`](Request_RequestSubscription)

## Nested Type Aliases

## Failure

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Fail to any `Error`.

``` swift
public typealias Failure = Error
```

</dd>
</dl>

## Output

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Output a `Response` item.

``` swift
public typealias Output = Response
```

</dd>
</dl>

## Enumeration Cases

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

## Initializers

## init(\_:through:)

Init.

``` swift
public init(_ endpoint: Endpoint, through requester: Requester = .default)
```

### Parameters

  - endpoint: A valid `Endpoint`.
  - requester: A valid `Requester`. Defaults to `.default`.

## init(request:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Init.

``` swift
public init(request: Request)
```

  - parameter request: A valid `Request`.

</dd>
</dl>

## init(request:subscriber:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Init.

``` swift
public init(request: Request, subscriber: Subscriber)
```

### Parameters

  - request: A valid `Request`.
  - subscriber: The `Subscriber`.

</dd>
</dl>

## Properties

## endpoint

The current endpoint.

``` swift
var endpoint: Endpoint
```

## request

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

A valid `Request`.

``` swift
var request: Request
```

</dd>
</dl>

## subscriber

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

A `Subscriber`.

``` swift
var subscriber: Subscriber?
```

</dd>
</dl>

## task

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

A `Requester.Task`.

``` swift
var task: Requester.Task?
```

</dd>
</dl>

## Methods

## authenticating(with:)

Authenticate `self` through the authentication `response`.

``` swift
public func authenticating(with response: Secret) -> Request
```

  - parameter response: A `Secret`.

## cancel()

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Cancel.

``` swift
public func cancel()
```

</dd>
</dl>

## onComplete(\_:)

Add completion block.

``` swift
public func onComplete(_ onComplete: @escaping (Result<Requester.Task.Response<Response>, Swift.Error>) -> Void) -> Request
```

  - parameter onComplete: A block accepting `Result<Response, Error>`.

## onCompleteData(\_:)

Add completion block.

``` swift
public func onCompleteData(_ onComplete: @escaping (Result<Requester.Task.Response<Data>, Swift.Error>) -> Void) -> Request
```

  - parameter onComplete: A block accepting `Result<Data, Error>`.

## onCompleteString(encoding:\_:)

Add completion block.

``` swift
public func onCompleteString(encoding: String.Encoding = .utf8, _ onComplete: @escaping (Result<Requester.Task.Response<String>, Swift.Error>) -> Void) -> Request
```

### Parameters

  - encoding: A `String.Encoding`. Defaults to `.utf8`.
  - onComplete: A block accepting `Result<String, Error>`.

## receive(subscriber:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Receive the `Subscriber`.

``` swift
public func receive<S>(subscriber: S) where S: Subscriber, Failure == S.Failure, Output == S.Input
```

  - parameter subscriber: A valid `Subscriber`.

</dd>
</dl>

## request(\_:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Request. The default implementation does nothing.

``` swift
public func request(_ demand: Subscribers.Demand)
```

</dd>
</dl>

## responsePublisher()

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Return a `Response` publisher.

``` swift
func responsePublisher() -> RequestPublisher
```

</dd>
</dl>

## resume()

Create a new `Requester.Task` and start fetching data.

``` swift
@discardableResult public func resume() -> Requester.Task
```
