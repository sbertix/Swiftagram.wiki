# TransientStorage

A `struct` holding reference to all transient `Secret`s.

``` swift
public struct TransientStorage: Storage
```

> Note: Use when only dealing with one-shot `Secret`s.

## Inheritance

[`Storage`](Storage)

## Initializers

## init()

Init.

``` swift
public init()
```

## Methods

## all()

The implementation does nothing.

``` swift
public func all() -> [Secret]
```

### Returns

An empty `Array`.

## find(matching:)

The implementation does nothing.

``` swift
public func find(matching identifier: String) -> Secret?
```

### Returns

`nil`.

## remove(matching:)

The implementation does nothing.

``` swift
@discardableResult public func remove(matching identifier: String) -> Secret?
```

### Returns

`nil`.

## store(\_:)

The implementation does nothing.

``` swift
public func store(_ response: Secret)
```
