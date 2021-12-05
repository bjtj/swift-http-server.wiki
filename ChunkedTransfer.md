# ChunkedTransfer

ChunkedTransfer

``` swift
public class ChunkedTransfer: Transfer 
```

## Inheritance

[`Transfer`](./Transfer)

## Properties

### `status`

status

``` swift
public var status: TransferStatus = .idle
```

### `remainingData`

remaining buffer

``` swift
public var remainingData: Data? 
```

## Methods

### `read()`

``` swift
public func read() throws -> Data? 
```
