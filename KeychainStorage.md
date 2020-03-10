# KeychainStorage

A `struct` holding reference to all `Secret`s stored in the keychain.

``` swift
public struct KeychainStorage: Storage
```

> Note: ` KeychainStorage` is the encoded and ready-to-use alternative to `UserDefaultsStorage`. Add https://github.com/evgenyneu/keychain-swift to your dependencies and import it to start using it.

## Inheritance

[`Storage`](Storage)

## Initializers

## init(prefix:synchronizable:)

Init.

``` swift
public init(prefix: String = "swiftagram", synchronizable: Bool = false)
```

### Parameters

  - prefix: A `KeychainSwift` prefix.
  - synchronizable: A `Bool` representing whether the `Secret` should be shared through iCloud Keychain or not.

## Properties

## prefix

A `String` identifying the `KeychainSwift` prefix. Defaults to `swiftagram`. Defaults to `swiftagram`.

``` swift
let prefix: String
```

## synchronizable

A `Bool` identifying whether the `Secret`s should be synchronized through iCloud. Defaults to `false`.

``` swift
let synchronizable: Bool
```

## Methods

## all()

Return all `Secret`s stored in the `keychain`.

``` swift
public func all() -> [Secret]
```

### Returns

An `Array` of `Secret`s stored in the `keychain`.

## find(matching:)

Find a `Secret` stored in the keychain.

``` swift
public func find(matching identifier: String) -> Secret?
```

> Note: Use `Secret.stored` to access it.

### Returns

A `Secret` or `nil` if no response could be found.

## remove(matching:)

Delete a `Secret` in the keychain.

``` swift
@discardableResult public func remove(matching identifier: String) -> Secret?
```

### Returns

The removed `Secret` or `nil` if none was found.

## store(\_:)

Store a `Secret` in the keychain.

``` swift
public func store(_ response: Secret)
```

> Note: Prefer `Secret.store` to access it.
