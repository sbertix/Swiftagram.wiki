# UserDefaultsStorage

A `struct` holding reference to all `Authentication.Response`s stored in the `UserDefaults`.

``` swift
public struct UserDefaultsStorage: Storage
```

> Warning: `UserDefaults` are not safe for storing `Authentication.Response`s. **DO NOT USE THIS IN PRODUCTION**.

> Note: ` KeychainStorage` is the encoded and ready-to-use alternative to `UserDefaultsStorage`. Add https://github.com/evgenyneu/keychain-swift to your dependencies and import it to start using it.

## Inheritance

[`Storage`](Storage)

## Initializers

## init(userDefaults:)

Init.

``` swift
public init(userDefaults: UserDefaults = .standard)
```

  - parameter userDefaults: A `UserDefaults`.

## Methods

## all()

Return all `Authentication.Response`s stored in the  user defaults.

``` swift
public func all() -> [Authentication.Response]
```

### Returns

An `Array` of `Authentication.Response`s stored in the `userDefaults`.

## find(matching:)

Find an `Authentication.Response` stored in the user defaults.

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

Store an `Authentication.Response` in the user defaults.

``` swift
public func store(_ response: Authentication.Response)
```

> Note: Prefer `Authentication.Response.store` to access it.
