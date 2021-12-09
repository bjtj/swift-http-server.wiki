# HttpServer

Http Server Implementation

``` swift
public class HttpServer 
```

## Nested Type Aliases

### `connectionFilter`

Connection Filter

``` swift
public typealias connectionFilter = ((Socket) -> Bool)
```

### `monitorHandlerType`

Http Server Status Monitoring Handler Type

``` swift
public typealias monitorHandlerType = ((String?, HttpServer.Status, Error?) -> Void)
```

## Initializers

### `init(hostname:port:backlog:reusePort:)`

``` swift
public init(hostname: String? = nil, port: Int = 0, backlog: Int = 5, reusePort: Bool = true) 
```

## Properties

### `features`

features

``` swift
public var features: Features
```

### `running`

Is Running?

``` swift
public var running: Bool 
```

### `connectionFilter`

``` swift
public var connectionFilter: connectionFilter?
```

### `connectedSocketCount`

Connected Socket Count

``` swift
public var connectedSocketCount: Int 
```

### `serverAddress`

Get Server Address

``` swift
public var serverAddress: InetAddress? 
```

### `listeningPort`

Get Actual Listening Port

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

Set Monitoring Handler

``` swift
public func monitor(monitorName: String?, monitorHandler: monitorHandlerType?) -> Void 
```

### `run(readyHandler:)`

Run Http Server

``` swift
public func run(readyHandler: ((HttpServer, Error?) -> Void)? = nil) throws 
```

### `finish()`

Finish Http Server

``` swift
public func finish() 
```
