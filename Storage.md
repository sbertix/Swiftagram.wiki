# Storage

A `protocol` describing a form of `Storage` for `Authentication.Response`s.

``` swift
public protocol Storage
```

> Warning: `Authentication.Response`s contain sensitive information: avoid storing them unencrypted.

## Conforming Types

[`KeychainStorage`](KeychainStorage), [`TransientStorage`](TransientStorage), [`UserDefaultsStorage`](UserDefaultsStorage)

## Requirements

## all()

Return all `Authentication.Response`s stored in all elements.

``` swift
public func all() -> [Authentication.Response]
```

### Returns

An `Array` of `Authentication.Response`s stored in `self`.

## find(matching:)

Find the first `Authentication.Response` stored in one of the elements.

``` swift
public func find(matching identifier: String) -> Authentication.Response?
```

> Note: Prefer `Authentication.Response.stored` to access it.

### Returns

A `Response` or `nil` if no response could be found.

## remove(matching:)

``` swift
@discardableResult public func remove(matching identifier: String) -> Authentication.Response?
```

## removeAll()

Delete all cached `Authentication.Response`s.

``` swift
func removeAll()
```

## store(\_:)

Store an `Authentication.Response` in all elements.

``` swift
public func store(_ response: Authentication.Response)
```

> Note: Prefer `Authentication.Response.store` to access it.
