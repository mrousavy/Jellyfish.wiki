# View Models
Every **ViewModel** needs to implement the [`ObservableObject`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/ObservableObject.cs) class:

```cs
public class LoginViewModel : ObservableObject
{
    ...
}
```

Using this base class' [`Set`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/ObservableObject.cs#L37) function allows for quick notifying properties:

```cs
private string _username;
public string Username
{
    get => _username;
    set => Set(ref _username, value);
}
```

> If you are using [ReSharper](https://www.jetbrains.com/resharper/) you can define a [notify-property-changed-property template](https://github.com/mrousavy/Jellyfish/blob/master/NPPTemplate.md).

Or even cleaner (work in progress):
```cs
[Property]
public string Username { get; set; }
```