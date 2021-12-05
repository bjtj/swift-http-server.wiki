# HttpRequest

Http Request

``` swift
public class HttpRequest 
```

## Initializers

### `init(remoteSocket:header:)`

``` swift
public init(remoteSocket: Socket?, header: HttpHeader) throws 
```

## Properties

### `remoteSocket`

Remote socket

``` swift
public var remoteSocket: Socket?
```

### `header`

Header of http request

``` swift
public var header: HttpHeader 
```

### `body`

Body data

``` swift
public var body: Data?
```

### `method`

Method

``` swift
public var method: String 
```

### `uri`

URI

``` swift
public var uri: String 
```

### `path`

Path of URI

``` swift
public var path: String 
```

### `pathFragment`

Path Fragment

``` swift
public var pathFragment: String? 
```

### `` `protocol` ``

Http Protocol

``` swift
public var `protocol`: HttpSpecVersion? 
```

### `contentType`

Content Type

``` swift
public var contentType: String? 
```

### `contentLength`

Content Length

``` swift
public var contentLength: Int? 
```

## Methods

### `parameterNames()`

Parameter Names

``` swift
public func parameterNames() -> [String] 
```

### `parameter(_:)`

Query Parameters

``` swift
public func parameter(_ key: String) -> String? 
```

### `parameters(_:)`

Query Parameters

``` swift
public func parameters(_ key: String) -> [String]? 
```

### `pathParameter(_:)`

Path Parameter

``` swift
public func pathParameter(_ key: String) -> String? 
```

### `pathParameters(_:)`

Path Parameters

``` swift
public func pathParameters(_ key: String) -> [String]? 
```
