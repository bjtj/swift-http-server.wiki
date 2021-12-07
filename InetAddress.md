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

Inet version

``` swift
public var version: InetVersion
```

### `hostname`

Hostname

``` swift
public var hostname: String
```

### `port`

Port number

``` swift
public var port: Int32
```

### `description`

To String

``` swift
public var description: String 
```
