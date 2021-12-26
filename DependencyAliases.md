# DependencyAliases

``` swift
public struct DependencyAliases 
```

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `clear()`

``` swift
public mutating func clear() 
```

### `alias(dependency:to:)`

``` swift
public mutating func alias<T>(dependency: T, to default: T) where T: Hashable 
```

### `canonicalAlias(for:)`

``` swift
public func canonicalAlias<T>(for dependency: T) -> T where T: Hashable 
```

### `preimage(for:)`

``` swift
public func preimage<T>(for dependency: T) -> Set<T> where T: Hashable 
```
