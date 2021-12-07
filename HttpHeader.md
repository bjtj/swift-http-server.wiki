# HttpHeader

Http Header

``` swift
public class HttpHeader 
```

## Properties

### `specVersion`

HTTP Protocol Version

``` swift
public var specVersion: HttpSpecVersion?
```

### `firstLine`

First line

``` swift
public var firstLine 
```

### `contentLength`

Get `Content-Length` field value

``` swift
public var contentLength: Int? 
```

### `contentType`

Get `Content-Type` field value

``` swift
public var contentType: String? 
```

### `connectionType`

Get `Connection` field value

``` swift
public var connectionType: HttpConnectionType? 
```

### `transferEncoding`

Get `Transfer-Encoding` field value

``` swift
public var transferEncoding: TransferEncoding? 
```

### `expect`

Get `Expect` field value

``` swift
public var expect: String? 
```

### `isExpect100`

Check if `Expect` is 100-\*

``` swift
public var isExpect100: Bool 
```

### `description`

To Header String

``` swift
public var description: String 
```

## Methods

### `contains(key:)`

Check header fields contains the key (ignore case)

``` swift
public func contains(key: String?) -> Bool 
```

### `read(text:)`

Read Http Header from string

``` swift
public static func read(text: String) throws -> HttpHeader 
```
