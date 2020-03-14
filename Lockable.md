# Lockable

A `protocol` defining an element requiring a `Secret` to be resolved.

``` swift
public protocol Lockable
```

## Requirements

## Unlockable

A `protocol` defining an element allowing for authentication.

``` swift
public protocol Unlockable
```

## locked()

Lock `self` until a `Secret` is used for authenticating the request.

``` swift
func locked() -> Locked<Self>
```

### Returns

A `Locked<Self>` value wrapping `self`.
