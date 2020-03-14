# Paginatable

A `protocol` defining an expected `Response` type, ready for pagination.

``` swift
public protocol Paginatable: Expecting
```

## Inheritance

[`Expecting`](Expecting)

## Conforming Types

[`Paginated`](Paginated)

## Requirements

## expecting(\_:next:)

Wrap a new `Expected` value.

``` swift
func expecting<Response: DataMappable>(_ response: Response.Type, next: @escaping (Result<Response, Error>) -> String?) -> Paginated<Originating, Response>
```

### Parameters

  - response: A concrete `DataMappable` type.
  - next: The next `value` of the `URLQueryItem` user for paginating, based on the last `Response`.

### Returns

A modified copy of `self`.

## initial(\_:)

Set `initial`.

``` swift
func initial(_ initial: String?) -> Self
```

  - parameter initial: A valid optional `String`.

### Returns

A modified copy of `self`.

## key(\_:)

Set `key`.

``` swift
func key(_ key: String) -> Self
```

  - parameter key: A valid `String`.

### Returns

A modified copy of `self`.

## once()

Unwrap `Originating`.

``` swift
func once() -> Expected<Originating, Response>
```

### Returns

An `Expected` value.

## paginating(key:initial:next:)

Wrap in `Pagination`.

``` swift
func paginating(key: String = "max_id", initial: String? = nil, next: @escaping (Result<Response, Error>) -> String?) -> Paginated<Self, Response>
```

### Parameters

  - key: The `name` of the `URLQueryItem` used for paginating. Defaults to `max_id`.
  - initial: The inital `value` of the `URLQueryItem` used for paginating. Defaults to `nil`.
  - next: The next `value` of the `URLQueryItem` user for paginating, based on the last `Response`.

### Returns

A `Pagination` item.

## paginating(key:initial:next:)

Wrap in `Pagination`.

``` swift
func paginating(key: String = "max_id", initial: String? = nil, next: @escaping (Result<Response, Error>) -> String? = { try? $0.get().nextMaxId.string() }) -> Paginated<Self, Response>
```

### Parameters

  - key: The `name` of the `URLQueryItem` used for paginating. Defaults to `max_id`.
  - initial: The inital `value` of the `URLQueryItem` used for paginating. Defaults to `nil`.
  - next: The next `value` of the `URLQueryItem` user for paginating, based on the last `Response`. Defaults to `.nextMaxId.string()`.

### Returns

A `Pagination` item.
