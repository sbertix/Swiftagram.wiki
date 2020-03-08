# Requester.Queue

An `enum` identifying `DispatchQueue`s.

``` swift
enum Queue
```

## Inheritance

`Hashable`

## Enumeration Cases

## current

The current `DispatchQueue`.

``` swift
case current
```

## global

The global `DispatchQueue` matching quality of service.

``` swift
case global(qos: DispatchQoS.QoSClass)
```

## main

`DispatchQueue.main`

``` swift
case main
```

## Methods

## handle(\_:)

Perform `block` on the correct `DispatchQueue`.

``` swift
internal func handle(_ work: @escaping () -> Void)
```
