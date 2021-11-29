# HttpResponse

HttpResponse

``` swift
public class HttpResponse 
```

## Initializers

### `init(specVersion:code:)`

``` swift
public init(specVersion: HttpSpecVersion = .HTTP1_1, code: Int) 
```

### `init(specVersion:code:reason:)`

``` swift
public init(specVersion: HttpSpecVersion = .HTTP1_1, code: Int, reason: String?) 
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

## Methods

### `setStatus(code:reason:)`

``` swift
public func setStatus(code: Int, reason: String? = nil) 
```
