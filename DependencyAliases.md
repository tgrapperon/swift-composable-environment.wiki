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

### `standardAlias(for:)`

``` swift
public func standardAlias<T>(for dependency: T) -> T where T: Hashable 
```

### `aliasing(with:)`

``` swift
public func aliasing<T>(with dependency: T) -> Set<T> where T: Hashable 
```
