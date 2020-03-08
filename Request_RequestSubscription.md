# Request.RequestSubscription

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

``` swift
@available(OSX 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *) public final class RequestSubscription<Subscriber: Combine.Subscriber>: Subscription where Subscriber.Input == Response, Subscriber.Failure == Error
```

</dd>
</dl>

## Inheritance

`Subscription`

## Nested Types

[`Request.RequestSubscription.RequestPublisher`](Request_RequestSubscription_RequestPublisher)

## Initializers

## init(request:subscriber:)

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

Init.

``` swift
public init(request: Request, subscriber: Subscriber)
```

  - parameter request: A valid `Request`.

<!-- end list -->

  - parameter subscriber: The `Subscriber`.

</dd>
</dl>

## Properties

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
