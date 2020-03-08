# Authentication.Response

A `struct` defining an `Authentication` response.

``` swift
public struct Response: Codable
```

## Inheritance

`Codable`

## Initializers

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

## init?(data:)

Init with `data`.

``` swift
convenience init?(data: Data)
```

## Properties

## data

Store as `Data`.

``` swift
var data: Data
```

## id

A `String` representing the logged in user identifier.

``` swift
let id: String
```

## identifier

A `HTTPCookie` representing the logged in user identifier.

``` swift
let identifier: Data
```

## Methods

## store(in:)

``` swift
@discardableResult public func store(in storage: Storage) -> Authentication.Response
```

## store(in:)

``` swift
@discardableResult public func store<S: Storage>(in storage: S) -> Authentication.Response
```

## stored(with:in:)

Init from `Storage`.

``` swift
public static func stored<S: Storage>(with identifier: String, in storage: S) -> Response?
```

  - parameter identifier: The `ds_user_id` cookie value.

<!-- end list -->

  - parameter storage: A concrete-typed value conforming to the `Storage` protocol.
