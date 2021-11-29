# HttpServerRouter

Router

``` swift
public class HttpServerRouter 
```

## Methods

### `register(pattern:handler:)`

register router

``` swift
public func register(pattern: String, handler: HttpRequestHandler?) throws 
```

### `unregister(pattern:)`

unregister router

``` swift
public func unregister(pattern: String) 
```

### `dispatch(path:)`

dispatch router

``` swift
public func dispatch(path: String) -> HttpRequestHandler? 
```
