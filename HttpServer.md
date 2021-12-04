# HttpServer

Http Server Implementation

``` swift
public class HttpServer 
```

## Nested Type Aliases

### `monitorHandlerType`

``` swift
public typealias monitorHandlerType = ((String?, HttpServer.Status, Error?) -> Void)
```

## Initializers

### `init(hostname:port:backlog:reusePort:)`

``` swift
public init(hostname: String? = nil, port: Int = 0, backlog: Int = 5, reusePort: Bool = true) 
```

## Properties

### `running`

``` swift
public var running: Bool 
```

### `connectedSocketCount`

``` swift
public var connectedSocketCount: Int 
```

### `serverAddress`

Get Server Address

``` swift
public var serverAddress: InetAddress? 
```

### `listeningPort`

Get Listening Port

``` swift
public var listeningPort: Int32? 
```

## Methods

### `route(pattern:handler:)`

Set Router

``` swift
public func route(pattern: String, handler: HttpRequestHandler?) throws 
```

### `monitor(monitorName:monitorHandler:)`

set monitor

``` swift
public func monitor(monitorName: String?, monitorHandler: monitorHandlerType?) -> Void 
```

### `run(readyHandler:)`

run

``` swift
public func run(readyHandler: ((HttpServer, Error?) -> Void)? = nil) throws 
```

### `finish()`

``` swift
public func finish() 
```
