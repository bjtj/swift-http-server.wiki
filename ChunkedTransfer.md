# ChunkedTransfer

ChunkedTransfer

``` swift
public class ChunkedTransfer 
```

## Initializers

### `init(inputStream:bufferSize:)`

``` swift
public init(inputStream: InputStream, bufferSize: Int = 1024) 
```

## Properties

### `hasBytesAvailable`

``` swift
public var hasBytesAvailable: Bool 
```

## Methods

### `read(_:maxLength:)`

``` swift
public func read(_ buffer: UnsafeMutablePointer<UInt8>, maxLength: Int) -> Int 
```
