# SingularSubscription

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

A `class` defining a new `Subscription` specific for `Response`s coming from `Endpoint` requests.

``` swift
@available(OSX 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *) public final class SingularSubscription<Subscriber: Combine.Subscriber>: Subscription where Subscriber.Input: DataMappable, Subscriber.Failure == Error
```

</dd>
</dl>

## Inheritance

`Subscription`

## Initializers

## init(request:subscriber:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Init.

``` swift
public init<Request: Composable & Requestable & Singular>(request: Request, subscriber: Subscriber) where Subscriber.Input == Request.Response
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
