# Compatible

This namespace is used to provide non-clashing variants to the `DependencyKey` protocol and the
`@Dependency` property wrapper.

``` swift
public enum Compatible 
```

## Nested Type Aliases

### `DependencyKey`

You can use this typealias if `DependencyKey` is clashing with other modules offering
a similarly named protocol.

``` swift
public typealias DependencyKey = _Dependencies.DependencyKey
```

You should be able to replace:

``` swift
struct MainQueueKey: DependencyKey { … }
```

by

``` swift
struct MainQueueKey: Compatible.DependencyKey { … }
```

### `Dependency`

You can use this typealias if `@Dependency` is clashing with other modules offering
a similarly named property wrapper.

``` swift
public typealias Dependency = ComposableEnvironmentDependency
```

You should be able to replace

``` swift
@Dependency(\.mainQueue) var mainQueue
```

by

``` swift
@Compatible.Dependency(\.mainQueue) var mainQueue
```

### `Dependency`

You can use this typealias if `@Dependency` is clashing with other modules offering
a similarly named property wrapper.

``` swift
public typealias Dependency = ComposableEnvironmentDependency
```

You should be able to replace

``` swift
@Dependency(\.mainQueue) var mainQueue
```

by

``` swift
@Compatible.Dependency(\.mainQueue) var mainQueue
```

### `DependencyKey`

You can use this typealias if `DependencyKey` is clashing with other modules offering
a similarly named protocol.

``` swift
public typealias DependencyKey = _Dependencies.DependencyKey
```

You should be able to replace:

``` swift
struct MainQueueKey: DependencyKey { … }
```

by

``` swift
struct MainQueueKey: Compatible.DependencyKey { … }
```
