# Storage

A `protocol` describing a form of `Storage` for `Secret`s.

``` swift
public protocol Storage
```

> Warning: `Secret`s contain sensitive information: avoid storing them unencrypted.

## Conforming Types

[`KeychainStorage`](KeychainStorage), [`TransientStorage`](TransientStorage), [`UserDefaultsStorage`](UserDefaultsStorage)

## Requirements

## all()

Return all `Secret`s stored in all elements.

``` swift
public func all() -> [Secret]
```

### Returns

An `Array` of `Secret`s stored in `self`.

## find(matching:)

Find the first `Secret` stored in one of the elements.

``` swift
public func find(matching identifier: String) -> Secret?
```

> Note: Prefer `Secret.stored` to access it.

### Returns

A `Secret` or `nil` if no response could be found.

## remove(matching:)

Delete a `Secret` from all elements, and return the first found.

``` swift
@discardableResult public func remove(matching identifier: String) -> Secret?
```

### Returns

The removed `Secret` or `nil` if none was found.

## removeAll()

Delete all cached `Secret`s.

``` swift
func removeAll()
```

## store(\_:)

Store a `Secret` in all elements.

``` swift
public func store(_ response: Secret)
```

> Note: Prefer `Secret.store` to access it.
