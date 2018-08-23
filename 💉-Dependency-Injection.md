**Jellyfish** allows quick and easy [dependency injection 🌐](https://en.wikipedia.org/wiki/Dependency_injection) (or auto-wiring).

This can be useful when you want to [loosely couple 🌐](https://en.wikipedia.org/wiki/Loose_coupling) dependencies such as **properties**, **attributes**, **constructor parameters** and basic **variables**.

It is recommended to use one [`IInjector`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/IInjector.cs) (implementation: [`Injector`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/Injector.cs)) instance throughout the application and register any types as soon as possible (application startup):

##### App instance
```cs
partial class App : Application
{
    IInjector Injector { get; }
    App()
    {
        Injector = new Injector();
    }
}
```
##### Singleton
```cs
class Statics
{
    private static IInjector _instance;
    public static IInjector Instance => _instance ?? (_instance = new Injector());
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
To initialize a property using the Injector, use the [`Initialize`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/IInjector.cs#L120) function:
```cs
IUser user = Injector.Initialize<IUser>();
```
You can also use the [`Inject<T>`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/InjectionExtensions.cs#L15) extension method to inject all properties and fields into any object:
```cs
class LoginViewModel : ViewModel
{
    IUser User { get; set; }
    IDatabaseService _service;

    LoginViewModel()
    {
        this.Inject(Injector);
    }
}
```
> Or manually call [`InjectProperties<T>()`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/InjectionResolver.cs#L16) and [`InjectFields<T>()`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/DependencyInjection/InjectionResolver.cs#L48)

> See also: [View Model Locator 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%94%8D-View-Model-Locator)
