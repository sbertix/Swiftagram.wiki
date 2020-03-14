# Requestable

A `protocol` describing a valid `Request`.

``` swift
public protocol Requestable
```

## Requirements

## cycleTask(max:by:onChange:)

Prepare a pagination `Requester.Task`.

``` swift
func cycleTask(max: Int = .max, by requester: Requester = .default, onChange: @escaping (Result<Response, Error>) -> Void) -> Requester.Task
```

### Parameters

  - max: The maximum amount of time we should keep calling `next`. Defaults to `.max`.
  - requester: A `Requester`. Defaults to `.default`.
  - onChange: A block accepting a `DataMappable` and returning the next max id value.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## debugCycleTask(max:by:onChange:)

Prepare a pagination `Requester.Task`.

``` swift
func debugCycleTask(max: Int = .max, by requester: Requester = .default, onChange: @escaping (Requester.Task.Result<Response>) -> Void) -> Requester.Task
```

### Parameters

  - max: The maximum amount of time we should keep calling `next`. Defaults to `.max`.
  - requester: A `Requester`. Defaults to `.default`.
  - onChange: A block accepting a `DataMappable` and returning the next max id value.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## debugTask(by:onCompleted:)

Prepare a `Requester.Task`.

``` swift
func debugTask(by requester: Requester = .default, onCompleted: @escaping (Requester.Task.Result<Response>) -> Void) -> Requester.Task
```

### Parameters

  - requester: A `Requester`. Defaults to `.default`.
  - onCompleted: A block accepting a `DataMappable` and returning the next max id value.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.

## task(by:onCompleted:)

Prepare a `Requester.Task`.

``` swift
func task(by requester: Requester = .default, onCompleted: @escaping (Result<Response, Error>) -> Void) -> Requester.Task
```

### Parameters

  - requester: A `Requester`. Defaults to `.default`.
  - onCompleted: A block accepting a `DataMappable` and returning the next max id value.

### Returns

A `Requester.Task`. You need to `resume()` it for it to start.
