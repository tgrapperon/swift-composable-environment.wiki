# DependencyKey

Conform types to this protocol to define dependencies as `ComposableDependencies` computed
properties.

``` swift
public protocol DependencyKey 
```

You use this protocol like `EnvironmentKey` are used in SwiftUI. Types conforming to this
protocol can then be used to declare the dependency in the `ComposableDependencies` namespace.

## Requirements

### Value

``` swift
associatedtype Value
```

### defaultValue

The default value returned when accessing the corresponding dependency when no value was
defined by one of its parents.

``` swift
static var defaultValue: Self.Value 
```
