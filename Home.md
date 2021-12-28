# Types

  - [ComposableEnvironment](./ComposableEnvironment):
    The base class of your environments.
  - [GlobalEnvironment](./GlobalEnvironment)
  - [GlobalDependenciesAccessing](./GlobalDependenciesAccessing)
  - [DerivedEnvironment](./DerivedEnvironment):
    Use this property wrapper to declare child `ComposableEnvironment` in a
    `ComposableEnvironment` subclass.
  - [ComposableEnvironment](./ComposableEnvironment)
  - [DerivedEnvironment](./DerivedEnvironment):
    Use this property wrapper to declare some child `GlobalEnvironment` in a
    `GlobalEnvironment` parent.
  - [Dependency](./Dependency):
    Use this property wrapper to declare depencies in a `ComposableEnvironment` subclass.
  - [AliasBuilder](./AliasBuilder):
    A type that is used to configure dependencies aliases when using the `DerivedEnvironment`
    property wrapper.
  - [Dependency](./Dependency):
    Use this property wrapper to access global depencies anywhere.
  - [AliasBuilder](./AliasBuilder):
    A type that is used to configure dependencies aliases when using the `DerivedEnvironment`
    property wrapper.
  - [Dependencies](./Dependencies):
    This type acts as a namespace to reference your dependencies.
  - [DependencyAliases](./DependencyAliases)

# Protocols

  - [GlobalDependenciesAccessing](./GlobalDependenciesAccessing):
    A marker protocol that provides convenient access to global dependencies.
  - [GlobalEnvironment](./GlobalEnvironment):
    A protocol characterizing a type that has no local dependencies.
  - [DependencyKey](./DependencyKey):
    Conform types to this protocol to define dependencies as `Dependencies` computed
    properties.

# Global Typealiases

  - [ComposableDependencies](./ComposableDependencies)

# Global Functions

  - [\_createDependencies()](./_createDependencies\(\))
  - [\_merge(\_:​to:​)](./_merge\(__to_\))

# Extensions

  - [Reducer](./Reducer)
