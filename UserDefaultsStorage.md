# UserDefaultsStorage

A `struct` holding reference to all `Secret`s stored in the `UserDefaults`.

``` swift
public struct UserDefaultsStorage: Storage
```

> Warning: `UserDefaults` are not safe for storing `Secret`s. **DO NOT USE THIS IN PRODUCTION**.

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

Return all `Secret`s stored in the  user defaults.

``` swift
public func all() -> [Secret]
```

### Returns

An `Array` of `Secret`s stored in the `userDefaults`.

## find(matching:)

Find a `Secret` stored in the user defaults.

``` swift
public func find(matching identifier: String) -> Secret?
```

> Note: Use `Secret.stored` to access it.

### Returns

A `Secret` or `nil` if no response could be found.

## remove(matching:)

Delete a `Secret` in the user defaults.

``` swift
@discardableResult public func remove(matching identifier: String) -> Secret?
```

### Returns

The removed `Secret` or `nil` if none was found.

## store(\_:)

Store a `Secret` in the user defaults.

``` swift
public func store(_ response: Secret)
```

> Note: Prefer `Secret.store` to access it.
