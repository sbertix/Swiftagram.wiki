# Endpoints.Archive.Direct

A `struct` holding reference to `direct_v2` `Endpoint`s. Requires authentication.

``` swift
public struct Direct
```

## Nested Types

[`Endpoints.Archive.Direct.Feed`](Endpoints_Archive_Direct_Feed)

## Properties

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
