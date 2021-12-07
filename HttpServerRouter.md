# HttpServerRouter

Router

``` swift
public class HttpServerRouter 
```

## Methods

### `register(pattern:handler:)`

Register route

``` swift
public func register(pattern: String, handler: HttpRequestHandler?) throws 
```

  - Parameter pattern exact matching pattern or \*\* wildcard pattern

  - Parameter handler handler for http request

### `unregister(pattern:)`

Unregister route

``` swift
public func unregister(pattern: String) 
```

### `dispatch(path:)`

Dispatch handler with path

``` swift
public func dispatch(path: String) -> HttpRequestHandler? 
```
