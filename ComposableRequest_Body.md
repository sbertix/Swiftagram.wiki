# ComposableRequest.Body

An `enum` representing a `URLRequest` possible `httpBody`-s.

``` swift
public enum Body
```

## Inheritance

`Hashable`

## Nested Types

[`ComposableRequest.Body.Method`](ComposableRequest_Body_Method)

## Enumeration Cases

## data

A `Data` value.

``` swift
case data(: Data)
```

## parameters

A `Dictionary` of `String`s.

``` swift
case parameters(: [String: String])
```
