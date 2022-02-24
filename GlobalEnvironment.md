# GlobalEnvironment

A protocol characterizing a type that has no local dependencies.

``` swift
public protocol GlobalEnvironment: GlobalDependenciesAccessing 
```

If your environment has no local dependencies, that is, if all dependencies are global, you can
make it conform to `GlobalEnvironment`. This opens access to environment-less pullbacks on
Reducers using this environment.

The only requirement is to provide an argument-less initializer. A default implementation is
provided.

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
