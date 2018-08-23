**Jellyfish** allows quick and easy [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) (or auto-wiring).

This can be useful when you want to [loosely couple](https://en.wikipedia.org/wiki/Loose_coupling) dependencies such as **properties**, **fields**, **constructor parameters** and basic **variables**.

There are 3 major components in the **Jellyfish dependency injection system**:
* `IInjector`: **Keeps track of all type-to-instance bindings** to initialize a given type at any point (e.g.: `IUser` gets initialized with `() => new User()`). In most cases, you only need **one instance** of the `IInjector` in your application (singleton).
* `[Dependency] Attribute`: Marks **fields** or **properties** as _dependencies_ to be injected by the `InjectionResolver`.
* `InjectionResolver`: Provides functions for initializing **fields**, **properties** or **constructors**. Uses the `IInjector` for actual type-to-instance binding lookups.

<br/>

It is recommended to use one [`IInjector`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/IInjector.cs) (implementation: [`Injector`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/Injector.cs)) instance throughout the application and register any types as soon as possible (application startup):

##### Singleton
```cs
class Instances
{
    private static IInjector _injector;
    public static IInjector Injector => _injector ?? (_injector = new Injector());
}
```

##### App initialization
```cs
partial class App : Application
{
    App()
    {
        Instances.Injector.Register<..>();
    }
}
```

## Registering
To register a type for dependency injection, use the [`Register` overloads](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/IInjector.cs#L10-L88) in the [`IInjector`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/IInjector.cs) interface.

#### Binding
The Injector will automatically call the matching constructor when using type bindings:
```cs
Injector.Register<IUser, User>();                // bind generic types
Injector.Register<IUser, User>("John", "Smith"); // bind with constructor arguments
Injector.Register(typeof(IUser), typeof(User));  // bind types
```

#### Templating
The Injector will call the template function everytime an initialization request for the given type is made:
```cs
Injector.Register<IUser>(() => new User("John", "Smith")); // template generic types
Injector.Register(typeof(IUser), () => new User());        // template types
```

#### Defining
The Injector will assign a pre-defined value (**Singleton**) to the property an initialization request is made on:
```cs
Injector.Register<IUser>(myUser);
```

<br />

## Initializing
To initialize a property using the Injector, the [`Initialize<T>()`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/IInjector.cs#L120) type-to-instance binding lookup function is called.

#### Manually
You can manually call `Initialize<T>()` to initialize the given type (`T`).
```cs
IUser user = Injector.Initialize<IUser>();
```

#### Auto-Inject extension
The [`Inject<T>()`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/InjectionExtensions.cs#L15) extension method automatically initializes all fields and properties with the [`[Dependency]`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Attributes/DependencyAttribute.cs) attribute:

```cs
class LoginViewModel : ViewModel
{
    [Dependency]
    IUser User { get; set; }
    [Dependency]
    IDatabaseService _service;

    LoginViewModel()
    {
        this.Inject(Injector);
    }
}
```

`Initialize<T>()` will call the following methods:
* [`InjectProperties<T>(T, IInjector)`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/InjectionResolver.cs#L16)
* [`InjectFields<T>(T, IInjector)`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/InjectionResolver.cs#L54)

> If the field or property **is not null**, the Injector will ignore it to prevent overriding of existing values.


#### Constructor Injection
Some classes (e.g.: View-Models) **require** a service or some other sort of dependency. This dependency is often required upon object initialization (_constructor parameter_):

```cs
class UsersViewModel : ViewModel
{
    // required parameter
    UsersViewModel(IDatabaseService service)
    { ... }
}
```
To inject parameters, use the [`InjectConstructor<T>(IInjector)`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/InjectionResolver.cs#L92) function:
```cs
var viewModel = InjectionResolver.InjectConstructor<UsersViewModel>(Injector);
```
The `InjectionResolver` will automatically look up any public constructors and tries to find the parameter types in the `Injector` instance. If no valid constructors could be found, an exception is thrown.

> See also: [View Model Locator 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%94%8D-View-Model-Locator)
