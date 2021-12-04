# HttpResponse

HttpResponse

``` swift
public class HttpResponse 
```

## Initializers

### `init(specVersion:statusCode:)`

``` swift
public init(specVersion: HttpSpecVersion = .http1_1, statusCode: HttpStatusCode) 
```

## Properties

### `header`

``` swift
public var header 
```

### `_data`

``` swift
public var _data: Data?
```

### `data`

``` swift
public var data: Data? 
```

### `code`

``` swift
public var code: Int 
```

### `reason`

``` swift
public var reason: String? 
```

### `contentType`

``` swift
public var contentType: String? 
```

### `status`

``` swift
public var status: HttpStatusCode? 
```

## Methods

### `setStatus(code:reason:)`

``` swift
@available(*, deprecated, renamed: "status")
    public func setStatus(code: Int, reason: String? = nil) 
```
