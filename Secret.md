# Secret

A `struct` defining an `Authenticator` response.

``` swift
public struct Secret: Codable
```

## Inheritance

`Codable`

## Nested Types

[`Secret.Error`](Secret_Error), [`Secret.Key`](Secret_Key)

## Enumeration Cases

## crossSiteRequestForgery

The cross site request forgery token.

``` swift
case crossSiteRequestForgery
```

## identifier

The identifier.

``` swift
case identifier
```

## invalidCookie

A decoding error.

``` swift
case invalidCookie
```

## session

The session.

``` swift
case session
```

## Initializers

## init(from:)

Decoding.

``` swift
public init(from decoder: Decoder) throws
```

  - parameter encoder: A `Decoder`.

## init(identifier:crossSiteRequestForgery:session:)

Init.

``` swift
public init(identifier: HTTPCookie, crossSiteRequestForgery: HTTPCookie, session: HTTPCookie)
```

  - parameter identifier: The `ds_user_id` cookie value.

<!-- end list -->

  - parameter crossSiteRequestForgery: The `csrftoken` cookie value.

<!-- end list -->

  - parameter session: The `sessionid` cookie value.

## Properties

## id

A `String` representing the logged in user identifier.

``` swift
var id: String
```

## identifier

A `HTTPCookie` representing the logged in user identifier.

``` swift
let identifier: HTTPCookie
```

## Methods

## encode(to:)

Encoding.

``` swift
public func encode(to encoder: Encoder) throws
```

  - parameter encoder: An `Encoder`.

## store(in:)

``` swift
@discardableResult public func store<S: Storage>(in storage: S) -> Secret
```

## store(in:)

``` swift
@discardableResult public func store(in storage: Storage) -> Secret
```

## stored(with:in:)

Init from `Storage`.

``` swift
public static func stored<S: Storage>(with identifier: String, in storage: S) -> Secret?
```

  - parameter identifier: The `ds_user_id` cookie value.

<!-- end list -->

  - parameter storage: A concrete-typed value conforming to the `Storage` protocol.
