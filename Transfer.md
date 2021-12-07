# Transfer

Transfer protocol

``` swift
public protocol Transfer 
```

## Requirements

### status

Transfer Status

``` swift
var status: TransferStatus 
```

### remainingData

Remaining data after process done

``` swift
var remainingData: Data? 
```

### read()

Read

``` swift
func read() throws -> Data?
```
