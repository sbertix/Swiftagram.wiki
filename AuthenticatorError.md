# AuthenticatorError

An `enum` describing `Authentictor` specific `Error`s.

``` swift
public enum AuthenticatorError
```

## Inheritance

`Error`

## Enumeration Cases

## checkpoint

Checkpoint encountered.

``` swift
case checkpoint(: Checkpoint?)
```

## invalidCode

Invalid code.

``` swift
case invalidCode
```

## invalidCookies

Invalid cookies.

``` swift
case invalidCookies
```

## invalidPassword

Invalid password.

``` swift
case invalidPassword
```

## invalidResponse

Invalid response.

``` swift
case invalidResponse
```

## invalidURL

Invalid URL.

``` swift
case invalidURL
```

## invalidUsername

Invalid username.

``` swift
case invalidUsername
```

## retry

Try again immediately.

``` swift
case retry
```

## twoFactor

Two factor challenge encountered

``` swift
case twoFactor(: TwoFactor?)
```
