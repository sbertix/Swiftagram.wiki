# Request

A `class` binding a specific Instagram endpoint to an `Account`.

``` swift
public final class Request
```

## Nested Types

[`Request.Error`](Request_Error)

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

## Properties

## endpoint

The current endpoint.

``` swift
var endpoint: Endpoint
```

## Methods

## authenticating(with:)

Authenticate `self` through the authentication `response`.

``` swift
public func authenticating(with response: Secret) -> Request
```

  - parameter response: A `Secret`.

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
