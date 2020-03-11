# EndpointSubscription

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

A `class` defining a new `Subscription` specific for `Response`s coming from `Endpoint` requests.

``` swift
@available(OSX 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *) public final class EndpointSubscription<Subscriber: Combine.Subscriber, Response: DataMappable>: Subscription where Subscriber.Input == Response, Subscriber.Failure == Error
```

</dd>
</dl>

## Inheritance

`Subscription`

## Nested Types

[`EndpointSubscription.EndpointPublisher`](EndpointSubscription_EndpointPublisher)

## Initializers

## init(request:subscriber:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Init.

``` swift
public init(request: Endpoint, subscriber: Subscriber)
```

### Parameters

  - request: A valid `Endpoint`.
  - subscriber: The `Subscriber`.

</dd>
</dl>

## Methods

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
