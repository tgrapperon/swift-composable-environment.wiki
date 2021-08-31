# Types

  - [ComposableEnvironment](./ComposableEnvironment):
    The base class of your environments.
  - [DerivedEnvironment](./DerivedEnvironment):
    Use this property wrapper to declare child `ComposableEnvironment` in a
    `ComposableEnvironment` subclass.
  - [ComposableDependencies](./ComposableDependencies):
    This type acts as a namespace to reference your dependencies.
  - [Dependency](./Dependency):
    Use this property wrapper to declare depencies in a `ComposableEnvironment` subclass.

# Protocols

  - [DependencyKey](./DependencyKey):
    Conform types to this protocol to define dependencies as `ComposableDependencies` computed
    properties.

# Extensions

  - [Reducer](./Reducer)
