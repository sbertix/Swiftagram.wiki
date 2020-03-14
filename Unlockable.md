# Lockable.Lockable.Unlockable

A `protocol` defining an element allowing for authentication.

``` swift
public protocol Unlockable
```

## Conforming Types

[`Locked`](Locked)

## Requirements

## Locked

The associated `Lockable`.

``` swift
associatedtype Locked
```

## authenticating(with:)

Unlock the underlying `Locked`.

``` swift
func authenticating(with secret: Secret) -> Locked
```

  - parameter secret: A valid `Secret`.
