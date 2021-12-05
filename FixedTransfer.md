# FixedTransfer

FixedTransfer

``` swift
public class FixedTransfer : Transfer 
```

## Inheritance

[`Transfer`](./Transfer)

## Properties

### `status`

Transfer status

``` swift
public var status: TransferStatus = .idle
```

### `remainingData`

Remaining data

``` swift
public var remainingData: Data?
```

## Methods

### `read()`

Read

``` swift
public func read() throws -> Data? 
```
