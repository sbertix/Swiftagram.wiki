# Paginated

A `struct` for changing expected `Paginatable`s.

``` swift
public struct Paginated<Originating: Singular, Response: DataMappable>: Paginatable
```

## Inheritance

[`Paginatable`](Paginatable)

## Properties

## initial

The inital `value` of the `URLQueryItem` used for paginating.

``` swift
var initial: String?
```

## key

The `name` of the `URLQueryItem` used for paginating.

``` swift
var key: String
```

## next

The next `value` of the `URLQueryItem` user for paginating, based on the last `Response`.

``` swift
var next: (Result<Response, Error>) -> String?
```

## paginatable

The associated expectation.

``` swift
var paginatable: Originating
```
