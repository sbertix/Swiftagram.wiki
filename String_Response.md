# String.Response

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

## init(data:options:)

``` swift
init(data: Data, options: JSONSerialization.ReadingOptions = .allowFragments) throws
```

## Properties

## any

`Any`.

``` swift
var any: Any
```

## array

`[DynamicResponse]` if `.array` or `nil`.

``` swift
var array: [Response]?
```

## beautifiedDescription

Returned a beautified description.

``` swift
var beautifiedDescription: String
```

## bool

`Bool` if  `.bool`, `.int`, `.string` or `nil`.

``` swift
var bool: Bool?
```

## dictionary

`[String: DynamicResponse]` if `.dictionary` or `nil`.

``` swift
var dictionary: [String: Response]?
```

## double

`Double` if `.double`, `.int` or `nil`.

``` swift
var double: Double?
```

## int

`Int` if `.int` or `nil`.

``` swift
var int: Int?
```

## string

`String` if `.string`, `.url` or `nil`.

``` swift
var string: String?
```

## url

`URL` if `.url` or `nil`.

``` swift
var url: URL?
```

## Methods

## data(options:)

``` swift
func data(options: JSONSerialization.WritingOptions = []) throws -> Data
```
