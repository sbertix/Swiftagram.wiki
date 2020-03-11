# EndpointSubscription.EndpointPublisher

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

A `struct` defining a new `Publisher` specific for `Response`s coming from`Endpoint` requests.

``` swift
@available(OSX 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *) public struct EndpointPublisher<Response: DataMappable>: Publisher
```

</dd>
</dl>

## Inheritance

`Publisher`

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

## Initializers

## init(request:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Init.

``` swift
public init(request: Endpoint)
```

  - parameter request: A valid `Endpoint`.

</dd>
</dl>

## Methods

## publish()

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Return a `Response` publisher.

``` swift
func publish() -> EndpointPublisher<Response>
```

</dd>
</dl>

## publish(response:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Return a `Response` publisher.

``` swift
func publish<Response: DataMappable>(response: Response.Type) -> EndpointPublisher<Response>
```

  - parameter response: A `DataMappable` concrete type.

</dd>
</dl>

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
