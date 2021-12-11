# HttpServerError

HttpServerError

``` swift
public enum HttpServerError: Error 
```

## Inheritance

`Error`

## Enumeration Cases

### `socketClosed`

``` swift
case socketClosed
```

### `socketFailed`

``` swift
case socketFailed(string: String)
```

### `alreadyRunning`

``` swift
case alreadyRunning
```

### `insufficientHeaderString`

``` swift
case insufficientHeaderString
```

### `operationFailed`

``` swift
case operationFailed(string: String)
```

### `custom`

``` swift
case custom(string: String)
```

### `illegalArgument`

``` swift
case illegalArgument(string: String)
```

### `unknownProtocolVersion`

``` swift
case unknownProtocolVersion(string: String)
```

### `httpResponse`

``` swift
case httpResponse(status: HttpStatusCode, fields: [String:String]?, data: Data?)
```
