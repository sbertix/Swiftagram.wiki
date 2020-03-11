# Response

An `enum` holding reference to possible `JSON` objects.

``` swift
@dynamicMemberLookup public enum Response
```

## Inheritance

`Equatable`

## Enumeration Cases

## array

An `Array`.

``` swift
case array(: [Response])
```

## dictionary

A `Dictionary`.

``` swift
case dictionary(: [String: Response])
```

## none

An empty value.

``` swift
case none
```

## number

A `Bool`, `Double` or `Int`.

``` swift
case number(: NSNumber)
```

## string

A `String`.

``` swift
case string(: String)
```

## Initializers

## init(\_:)

``` swift
public init(_ object: Any)
```

## Properties

## beautifiedDescription

Returned a beautified description.

``` swift
var beautifiedDescription: String
```

## Methods

## any()

`Any`.

``` swift
public func any() -> Any
```

## array()

`[DynamicResponse]` if `.array` or `nil`.

``` swift
public func array() -> [Response]?
```

## bool()

`Bool` if  `.bool`, `.int`, `.string` or `nil`.

``` swift
public func bool() -> Bool?
```

## dictionary()

`[String: DynamicResponse]` if `.dictionary` or `nil`.

``` swift
public func dictionary() -> [String: Response]?
```

## double()

`Double` if `.double`, `.int` or `nil`.

``` swift
public func double() -> Double?
```

## int()

`Int` if `.int` or `nil`.

``` swift
public func int() -> Int?
```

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

## string()

`String` if `.string`, `.url` or `nil`.

``` swift
public func string() -> String?
```

## url()

`URL` if `.url` or `nil`.

``` swift
public func url() -> URL?
```
