# HttpRequest

``` swift
public class HttpRequest 
```

## Initializers

### `init(remoteSocket:header:)`

``` swift
public init(remoteSocket: Socket?, header: HttpHeader?) 
```

## Properties

### `remoteSocket`

``` swift
public var remoteSocket: Socket?
```

### `header`

``` swift
public var header: HttpHeader 
```

### `body`

``` swift
public var body: Data?
```

### `method`

``` swift
public var method: String 
```

### `path`

``` swift
public var path: String 
```

### `` `protocol` ``

``` swift
public var `protocol`: HttpSpecVersion? 
```

### `contentType`

``` swift
public var contentType: String? 
```

### `contentLength`

``` swift
public var contentLength: Int? 
```
