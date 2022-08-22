# GlobalEnvironment

``` swift
@available(
  *, deprecated,
  message:
    """
  If you are transitioning from `GlobalEnvironment`, you should make sure that is type is a \
  subclass of `ComposableEnvironment`.
  
  If your environment is a `struct`, replacing this by `class` should allow the project to build \
  and run again as a temporary workaround.

  If you are not transitioning from `GlobalEnvironment`, you should not have to use this type \
  at all. It is only provided to help transitioning projects from `GlobalEnvironment` to \
  `ComposableEnvironment`.
  """
)
open class GlobalEnvironment: ComposableEnvironment 
```

## Inheritance

[`ComposableEnvironment`](./ComposableEnvironment), [`ComposableEnvironment`](./ComposableEnvironment), [`GlobalDependenciesAccessing`](./GlobalDependenciesAccessing), [`GlobalDependenciesAccessing`](./GlobalDependenciesAccessing)

## Initializers

### `init()`

``` swift
public required init() 
```

## Requirements

### init()

An argument-less initializer.

``` swift
init()
```
