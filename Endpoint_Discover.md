# Endpoint.Discover

A `struct` holding reference to `discover` `Endpoint`s. Requires authentication.

``` swift
struct Discover
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.discover.defaultHeader().locked()
```

## explore

The explore feed.

``` swift
let explore = base.explore.paginating()
```
