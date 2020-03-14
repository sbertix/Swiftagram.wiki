# Endpoint.Archive

A `struct` holding reference to `archive` `Endpoint`s. Requires authentication.

``` swift
struct Archive
```

## Properties

## base

The base endpoint.

``` swift
let base = Endpoint.version1.archive.defaultHeader().locked()
```

## stories

Archived stories.

``` swift
let stories = base.reel.day_shells.paginating()
```
