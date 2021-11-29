# InetAddress

InetAddress

``` swift
public class InetAddress 
```

## Initializers

### `init(version:hostname:port:)`

``` swift
public init(version: InetVersion, hostname: String, port: Int32) 
```

### `init?(addr:)`

``` swift
public init?(addr: UnsafeMutablePointer<sockaddr>?) throws 
```

## Properties

### `version`

``` swift
public var version: InetVersion
```

### `hostname`

``` swift
public var hostname: String
```

### `port`

``` swift
public var port: Int32
```

### `description`

``` swift
public var description: String 
```
