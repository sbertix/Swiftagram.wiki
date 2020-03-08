# BasicAuthenticator

A `class` describing an `Authenticator` using `username` and `password`.

``` swift
public final class BasicAuthenticator<Storage: Swiftagram.Storage>: Authenticator
```

``` swift
/// A strong reference to a 2FA object.
var twoFactor: TwoFactor? {
  didSet {
    guard let twoFactor = twoFactor else { return }
    // ask for the code and then pass it to `twoFactor.send`.
  }
}
/// A strong reference to a Checkpoint object.
var checkpoint: Checkpoint? {
  didSet {
    guard let checkpoint = checkpoint else { return }
    // ask for validation method then pass it to `checkpoint.request`,
    // before sending the code to through `checkpoint.send`.
  }
}

/// Login.
BasicAuthenticator(storage: KeychainStorage(),  // any `Storage`.
                   username: /* the username */,
                   password: /* the password */)
  .authenticate {
    switch $0 {
    case .failure(let error):
      switch error {
        case AuthenticatorError.checkpoint(let response): checkpoint = response
        case AuthenticatorError.twoFactor(let response): twoFactor = response
        default: print(error)
      }
    case .success: print("Logged in")
  }
```

## Inheritance

[`Authenticator`](Authenticator)

## Initializers

## init(storage:username:password:)

Init.

``` swift
public init(storage: Storage, username: String, password: String)
```

  - parameter storage: A concrete `Storage` value.

<!-- end list -->

  - parameter username: A `String` representing a valid username.

<!-- end list -->

  - parameter password: A `String` representing a valid password.

## Properties

## password

A `String` holding a valid password.

``` swift
var password: String
```

## storage

A `Storage` instance used to store `Authentication.Response`s.

``` swift
var storage: Storage
```

## userAgent

A `String` holding a custom user agent to be passed to every request.
Defaults to Safari on an iPhone with iOS 13.1.3.

``` swift
var userAgent: String = ["Mozilla/5.0 (iPhone; CPU iPhone OS 13_1_3 like Mac OS X)",
                                    "AppleWebKit/605.1.15 (KHTML, like Gecko)",
                                    "Version/13.0.1 Mobile/15E148 Safari/604.1"].joined()
```

## username

A `String` holding a valid username.

``` swift
var username: String
```

## Methods

## authenticate(\_:)

Return an `Authentication.Response` and store it in `storage`.

``` swift
public func authenticate(_ onChange: @escaping (Result<Authentication.Response, Swift.Error>) -> Void)
```

  - parameter onChange: A block providing an `Authentication.Response`.

## userAgent(\_:)

Set `userAgent`.

``` swift
public func userAgent(_ userAgent: String?) -> BasicAuthenticator<Storage>
```

  - parameter userAgent: A `String` representing a valid user agent.
