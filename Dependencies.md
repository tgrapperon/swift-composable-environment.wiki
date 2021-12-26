# Dependencies

This type acts as a namespace to reference your dependencies.

``` swift
public struct Dependencies 
```

To declare a dependency, create a `DependencyKey`, and declare a computed property in this
type like you would declare a custom `EnvironmentValue` in SwiftUI. For example, if
`UUIDGeneratorKey` is a `DependencyKey` with `DependencyKey/Value` == `() -> UUID`:

``` swift
extension Dependencies {
  var uuidGenerator: () -> UUID {
    get { self[UUIDGeneratorKey.self] }
    set { self[UUIDGeneratorKey.self] = newValue }
  }
}
```

This dependency can then be referenced by its keypath `\.uuidGenerator` when invoking the
`Dependency` property wrapper.

## Methods

### `clearAliases()`

Use this static method to reset all aliases you may have set between dependencies.
You typically call this method during the `setUp()` method of some `XCTestCase` subclass:​

``` swift
static func clearAliases() 
```

``` swift
class SomeFeatureTests: XCTextCase {
  override func setUp() {
    super.setUp()
    Dependencies.clearAliases()
  }
  // …
}
```

### `_mergeFromUpstream(_:)`

``` swift
public mutating func _mergeFromUpstream(_ upstreamDependencies: Dependencies) 
```

  - Warning: This method is public for implementation reasons. You shouldn't have to call it
    when using the library.

### `_new()`

``` swift
public static func _new() -> Self 
```

  - Warning: This function is public for implementation reasons. You shouldn't have to call it
    when using the library.

### `clearAliases()`

Use this static method to reset all aliases you may have set between dependencies.
You typically call this method during the `setUp()` method of some `XCTestCase` subclass:​

``` swift
static func clearAliases() 
```

``` swift
class SomeFeatureTests: XCTextCase {
  override func setUp() {
    super.setUp()
    Dependencies.clearAliases()
  }
  // …
}
```
