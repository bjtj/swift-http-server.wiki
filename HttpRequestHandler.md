# HttpRequestHandler

HttpRequestHandler

``` swift
public protocol HttpRequestHandler 
```

## Requirements

### dumpBody

``` swift
var dumpBody: Bool 
```

### onHeaderCompleted(header:​request:​response:​)

``` swift
func onHeaderCompleted(header: HttpHeader, request: HttpRequest, response: HttpResponse) throws
```

### onBodyCompleted(body:​request:​response:​)

``` swift
func onBodyCompleted(body: Data?, request: HttpRequest, response: HttpResponse) throws
```
