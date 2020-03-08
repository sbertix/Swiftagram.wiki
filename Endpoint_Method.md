# Endpoint.Method

An `enum` holding reference to a `Endpoint`'s `Method`.

``` swift
enum Method
```

## Enumeration Cases

## default

Automatic. `.post` when a body is set, `.get` otherwise.

``` swift
case default
```

## get

GET.

``` swift
case get
```

## post

POST.

``` swift
case post
```

## Methods

## resolve(using:)

Resolve starting from a given `body`.

``` swift
internal func resolve(using body: Data?) -> String
```

  - parameter body: An optional `Data` holding the body of the request.
