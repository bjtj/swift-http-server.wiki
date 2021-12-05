# Transfer

Transfer protocol

``` swift
public protocol Transfer 
```

## Requirements

### status

``` swift
var status: TransferStatus 
```

### remainingData

``` swift
var remainingData: Data? 
```

### read()

``` swift
func read() throws -> Data?
```
