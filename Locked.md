# Locked

A `struct` locking a `Lockable` until a `Secret` is passed to it.

``` swift
public struct Locked<Lockable: Swiftagram.Lockable>: Unlockable
```

## Inheritance

[`Lockable.Lockable.Unlockable`](Lockable_Lockable_Unlockable)

## Properties

## lockable

A valid `Lockable`.

``` swift
var lockable: Lockable
```

## Methods

## authenticating(with:)

Unlock the underlying `Lockable`.

``` swift
public func authenticating(with secret: Secret) -> Lockable
```

  - parameter secret: A valid `Secret`.
