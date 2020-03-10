# RequestSubscription.RequestPublisher

<dl>
<dt><code>canImport(Combine)</code></dt>
<dd>

A `struct` defining a new `Publisher` specific for `Response`s coming from`Request`s.

``` swift
@available(OSX 10.15, iOS 13.0, tvOS 13.0, watchOS 6.0, *) public struct RequestPublisher: Publisher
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
public init(request: Request)
```

  - parameter request: A valid `Request`.

</dd>
</dl>

## Methods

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
