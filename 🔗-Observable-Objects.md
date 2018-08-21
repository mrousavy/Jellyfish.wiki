Every object with properties that need to be observed for changes needs to implement the [`ObservableObject`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs) class:

```cs
public class User : ObservableObject
{
    ...
}
```

For view models see: [View Models or Observable Objects 📖](https://github.com/mrousavy/Jellyfish/wiki/ViewModels-or-ObservableObjects).

Using the [`Set`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs#L39) function allows for quick notifying properties:

```cs
private string _username;
public string Username
{
    get => _username;
    set => Set(ref _username, value);
}
```

> If you are using [ReSharper](https://www.jetbrains.com/resharper/) you can define a [notify-property-changed-property template](https://github.com/mrousavy/Jellyfish/wiki/ReSharper-NPP-Template).

You can also force a `PropertyChanged` invocation by using the [`Notify`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs#L54) function:

```cs
public string UserString => $"{Title} {Username}";

public string Username
{
    get => _username;
    set
    {
        Set(ref _username, value);
        Notify(nameof(UserString));
    }
}
```
