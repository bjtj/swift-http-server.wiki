# HttpHeader

Http Header

``` swift
public class HttpHeader 
```

## Properties

### `specVersion`

``` swift
public var specVersion: HttpSpecVersion?
```

### `firstLine`

``` swift
public var firstLine 
```

### `contentLength`

``` swift
public var contentLength: Int? 
```

### `contentType`

``` swift
public var contentType: String? 
```

### `connectionType`

``` swift
public var connectionType: HttpConnectionType? 
```

### `transferEncoding`

``` swift
public var transferEncoding: TransferEncoding? 
```

### `expect`

``` swift
public var expect: String? 
```

### `isExpect100`

``` swift
public var isExpect100: Bool 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `contains(key:)`

``` swift
public func contains(key: String?) -> Bool 
```

### `read(text:)`

``` swift
public static func read(text: String) throws -> HttpHeader 
```
