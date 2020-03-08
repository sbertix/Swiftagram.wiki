# Endpoint.Direct

A `struct` holding reference to `direct_v2` `Endpoint`s. Requires authentication.

``` swift
struct Direct
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.direct_v2.defaultHeaderFields()
```

## threads

All threads.

``` swift
let threads = base.reel.inbox
```

## Methods

## thread(matching:)

A thread matching `identifier`.

``` swift
public static func thread(matching identifier: String) -> Endpoint
```

  - parameter identifier: A `String` holding reference to a valid thread identifier.
