The View-Model Locator helps **initializing and injecting View-Models and it's dependencies**.

### View-Model Locator
Begin by creating the View-Model Locator object:

```cs
public class ViewModelLocator
{
    private readonly IInjector _injector = new Injector();
    public UserViewModel UserViewModel => InjectionResolver.InjectConstructor<UserViewModel>(_injector);
    // other view models go here
}
```
> You can use a static singleton instance for the `injector` parameter - See [Dependency Injection 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%92%89-Dependency-Injection)

The `ViewModelLocator` has to be registered in the [Application Resources](https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/how-to-use-application-resources):
```xaml
<Application ...>
    <Application.Resources>
        <local:ViewModelLocator x:Key="ViewModelLocator" />
    </Application.Resources>
</Application>
```

### Locate a View-Model
To locate a View-Model, just bind to it using the `ViewModelLocator` as your `Source`:

```xaml
<UserControl
    ...
    DataContext="{Binding UserViewModel, Source={StaticResource ViewModelLocator}}">
```

This will automatically invoke the `InjectConstructor()` call and return an initialized `UserViewModel` instance.




> See [What is a ViewModelLocator? 🌐](https://stackoverflow.com/questions/5462040/) and [View Model Locator in WPF 🌐](https://www.c-sharpcorner.com/UploadFile/20c06b/viewmodel-locator-in-wpf/)