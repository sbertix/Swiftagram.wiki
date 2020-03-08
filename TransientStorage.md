# TransientStorage

A `struct` holding reference to all transient `Authentication.Response`s.

``` swift
public struct TransientStorage: Storage
```

> Note: Use when only dealing with one-shot `Authentication.Response`s.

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
public func all() -> [Authentication.Response]
```

### Returns

An empty `Array`.

## find(matching:)

The implementation does nothing.

``` swift
public func find(matching identifier: String) -> Authentication.Response?
```

### Returns

`nil`.

## remove(matching:)

``` swift
@discardableResult public func remove(matching identifier: String) -> Authentication.Response?
```

## store(\_:)

The implementation does nothing.

``` swift
public func store(_ response: Authentication.Response)
```
