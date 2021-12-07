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

Http Header

``` swift
public var header 
```

### `data`

Content Data and set content length with data size
TODO:​ support other transfer types

``` swift
public var data: Data? 
```

### `code`

Get/Set code part of firstline

``` swift
public var code: Int 
```

### `reason`

Get/Set reason part of firstline

``` swift
public var reason: String? 
```

### `contentType`

Get/Set content type of http header

``` swift
public var contentType: String? 
```

### `status`

Get/Set Http Status (code & reason)

``` swift
public var status: HttpStatusCode? 
```

## Methods

### `setStatus(code:reason:)`

Set Status (code & reason)
@deprecated use `status` computed variable

``` swift
@available(*, deprecated, renamed: "status")
    public func setStatus(code: Int, reason: String? = nil) 
```
