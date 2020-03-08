# Request.Completion.Error

An `enum` holding reference to `Request`-specific `Error`s.

``` swift
public enum Error
```

## Inheritance

`Swift.Error`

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

  - parameter endpoint: A valid `Endpoint`.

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
public func authenticating(with response: Authentication.Response) -> Request
```

  - parameter response: An `Authentication.Response`.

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

  - parameter onComplete: A block accepting `Result<String, Error>`.

<!-- end list -->

  - parameter encoding: A `String.Encoding`. Defaults to `.utf8`.

## resume()

``` swift
@discardableResult public func resume() -> Requester.Task
```
