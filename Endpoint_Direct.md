# Endpoint.Direct

A `struct` holding reference to `direct_v2` `Endpoint`s. Requires authentication.

``` swift
struct Direct
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.direct_v2.defaultHeader().locked()
```

## rankedRecipients

Top ranked recipients.

``` swift
let rankedRecipients = base.ranked_recipients
```

## threads

All threads.

``` swift
let threads = base.inbox.paginating(key: "cursor", initial: nil) { try? $0.get().oldestCursor.string() }
```

## Methods

## thread(matching:)

A thread matching `identifier`.

``` swift
public static func thread(matching identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid thread identifier.
