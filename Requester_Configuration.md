# Requester.Configuration

A `struct` defining a `Requester` settings.

``` swift
struct Configuration: Hashable
```

## Inheritance

`Hashable`

## Properties

## \`default\`

The default implementation for `Configuration`.

``` swift
let `default` = Configuration(sessionConfiguration: .default,
                                                    requestQueue: .current,
                                                    mapQueue: .global(qos: .userInitiated),
                                                    responseQueue: .main)
```

## mapQueue

A valid `Queue` in which to perform a `Completion`'s `Data` manipulation.

``` swift
var mapQueue: Queue
```

## requestQueue

A valid `Queue` in which to perform requests.

``` swift
var requestQueue: Queue
```

## responseQueue

A valid `Queue` in which to deliver responses.

``` swift
var responseQueue: Queue
```

## session

Return an associated `URLSession`.

``` swift
var session: URLSession
```

## sessionConfiguration

A `URLSessionConfiguration`.

``` swift
var sessionConfiguration: URLSessionConfiguration
```
