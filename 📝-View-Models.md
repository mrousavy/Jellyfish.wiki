Every **ViewModel** needs to implement the [`ViewModel`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ViewModel.cs) class:

```cs
class LoginViewModel : ViewModel
{
    ...
}
```

The `ViewModel` base class inherits from [`ObservableObject`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs) but provides additional functionality to a plain `ObservableObject` (see: [View Models or Observable Objects 📖](https://github.com/mrousavy/Jellyfish/wiki/ViewModels-or-ObservableObjects)).

Using the `ObservableObject` base class [`Set`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs#L39) function allows for quick notifying properties:

```cs
class LoginViewModel : ViewModel
{
    private User _user;
    public User User
    {
        get => _user;
        set => Set(ref _user, value);
    }
}
```

> If you are using [ReSharper](https://www.jetbrains.com/resharper/) you can define a [notify-property-changed-property template 📖](https://github.com/mrousavy/Jellyfish/wiki/ReSharper-NPP-Template).

You can also force a `PropertyChanged` invocation by using the [`Notify`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs#L54) function:

```cs
public string UserString => $"Mr./Mrs. {User}";

public User User
{
    get => _user;
    set
    {
        Set(ref _user, value);
        Notify(nameof(UserString));
    }
}
```

> See also: [View Model Locator 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%94%8D-View-Model-Locator)


### Data Templates
You can bind your **ViewModel** to a given **View** by defining a **DataTemplate** in a resource dictionary (e.g. `App.xaml`):
```xaml
<DataTemplate DataType="{x:Type login:LoginViewModel}">
    <login:LoginView />
</DataTemplate>
```
> "To present the type `LoginViewModel`, show a `LoginView` and set the `DataContext`"

WPF will automatically look up the bound view to the data template if you set the [`Content`](https://msdn.microsoft.com/en-us/library/system.windows.controls.contentcontrol.content(v=vs.110).aspx) of any control to your view model:

```xaml
<Window ...>
    <UserControl Content="{Binding CenterContent}" />
</Window>
```

```cs
class MainViewModel : ViewModel
{
    private object _centerContent;
    public object CenterContent
    {
        get => _centerContent;
        set => Set(ref _centerContent, value);
    }

    private void ShowLoginPage()
    {
        // Set content of UserControl to a ViewModel
        CenterContent = new LoginViewModel();
    }
}
```

As you can see, no UI code is required as WPF will automatically notice that the `CenterContent` changed, and look up the corresponding **View**.
