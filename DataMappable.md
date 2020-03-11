# DataMappable

A `protocol` describing an item describable from `Data`.

``` swift
public protocol DataMappable
```

## Requirements

## process(data:)

Accept `data` and returns it.

``` swift
public static func process(data: Data) -> Data
```

  - parameter data: Some `Data`.

## process(data:)

Accept `data` and returns an element of `String`.

``` swift
public static func process(data: Data) -> String
```

  - parameter data: Some `Data`.

## process(data:)

Accept `data` and returns an element of `Response`.

``` swift
public static func process(data: Data) -> Response
```

  - parameter data: Some `Data`.
