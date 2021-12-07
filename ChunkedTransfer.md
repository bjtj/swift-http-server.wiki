# ChunkedTransfer

ChunkedTransfer

``` swift
public class ChunkedTransfer: Transfer 
```

## Inheritance

[`Transfer`](./Transfer)

## Properties

### `status`

Status

``` swift
public var status: TransferStatus = .idle
```

### `remainingData`

Remaining Buffer

``` swift
public var remainingData: Data? 
```

## Methods

### `read()`

Process Read

``` swift
public func read() throws -> Data? 
```
