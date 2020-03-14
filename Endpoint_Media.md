# Endpoint.Media

A `struct` holding reference to `media` `Endpoint`s. Requires authentication.

``` swift
struct Media
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.media.defaultHeader().locked()
```

## Methods

## comments(for:)

A list of all comments the media matching `identifier`.

``` swift
public static func comments(for identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.

## likers(for:)

A list of all users liking the media matching `identifier`.

``` swift
public static func likers(for identifier: String) -> Paginated<Locked<ComposableRequest>, Response>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.

## permalink(for:)

The permalinkg for the media matching `identifier`.

``` swift
public static func permalink(for identifier: String) -> Locked<ComposableRequest>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.

## summary(for:)

A media matching `identifier`'s info.

``` swift
public static func summary(for identifier: String) -> Locked<ComposableRequest>
```

  - parameter identifier: A `String` holding reference to a valid media identifier.
