# Checkpoint

A `class` holding reference to a `Checkpoint`.

``` swift
public final class Checkpoint
```

## Properties

## availableVerification

A `Set` of `Verification` representing available methods.

``` swift
let availableVerification: Set<Verification>
```

## Methods

## requestCode(to:)

Request a code code through the selected `verification` method.

``` swift
public func requestCode(to verification: Verification)
```

  - parameter verification: A `Verification` item to send the code to.

## send(code:)

Send the received code.

``` swift
public func send(code: String)
```

  - parameter code: A `String` containing the authentication code.
