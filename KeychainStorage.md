# KeychainStorage

A `struct` holding reference to all `Authentication.Response`s stored in the keychain.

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

  - parameter prefix: A `KeychainSwift` prefix.

## Properties

## prefix

A `String` identifying the `KeychainSwift` prefix. Defaults to `swiftagram`. Defaults to `swiftagram`.

``` swift
let prefix: String
```

## synchronizable

A `Bool` identifying whether the `Authentication.Response`s should be synchronized through iCloud. Defaults to `false`.

``` swift
let synchronizable: Bool
```

## Methods

## all()

Return all `Authentication.Response`s stored in the `keychain`.

``` swift
public func all() -> [Authentication.Response]
```

### Returns

An `Array` of `Authentication.Response`s stored in the `keychain`.

## find(matching:)

Find an `Authentication.Response` stored in the keychain.

``` swift
public func find(matching identifier: String) -> Authentication.Response?
```

> Note: Use `Authentication.Response.stored` to access it.

### Returns

A `Response` or `nil` if no response could be found.

## remove(matching:)

``` swift
@discardableResult public func remove(matching identifier: String) -> Authentication.Response?
```

## store(\_:)

Store an `Authentication.Response` in the keychain.

``` swift
public func store(_ response: Authentication.Response)
```

> Note: Prefer `Authentication.Response.store` to access it.
