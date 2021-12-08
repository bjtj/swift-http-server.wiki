# Network

Network

``` swift
public class Network 
```

## Methods

### `getInetAddress(targetVersion:)`

Get representable inet address (avoid both ipv4 and ipv5 localhost)

``` swift
public static func getInetAddress(targetVersion: InetVersion = .ipv4) -> InetAddress? 
```

#### Parameters

  - targetVersion: target inet version (default: .ipv4)

### `getInetAddresses()`

Get Inet Address List

``` swift
public static func getInetAddresses() -> [InetAddress] 
```
