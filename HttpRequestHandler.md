# HttpRequestHandler

HttpRequestHandler

``` swift
public protocol HttpRequestHandler 
```

## Requirements

### dumpBody

Enable dump body if return value is true

``` swift
var dumpBody: Bool 
```

### onHeaderCompleted(header:​request:​response:​)

When header completed

``` swift
func onHeaderCompleted(header: HttpHeader, request: HttpRequest, response: HttpResponse) throws
```

### onBodyCompleted(body:​request:​response:​)

When body completed

``` swift
func onBodyCompleted(body: Data?, request: HttpRequest, response: HttpResponse) throws
```
