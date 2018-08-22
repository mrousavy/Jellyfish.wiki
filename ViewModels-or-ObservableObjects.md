In **Jellyfish** one distinguishes between an _observable object_ and a _view model_:
* [`ObservableObject`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs): An object that implements the [`INotifyPropertyChanged`](https://msdn.microsoft.com/en-us/library/system.componentmodel.inotifypropertychanged(v=vs.110).aspx) interface by notifying any subscribers upon property changes via the [`Set`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs#L39) method
* [`ViewModel`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ViewModel.cs): The actual **ViewModel** in the [MVVM Pattern](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel#Components_of_MVVM_pattern). A ViewModel also **inherits from ObservableObject**, but provides additional functionality specifically for ViewModels

### Examples
**View Model:**
```cs
class UserViewModel : ViewModel
{
    private User _user;
    public User User
    {
        get => _user;
        set => Set(ref _user, value);
    }

    [AutoCommand]
    public void LoginAction()
    {
        // ...
    }
}
```

**Observable Objects:**
```cs
class User : ObservableObject
{
    private string _name;
    public string Name
    {
        get => _name;
        set => Set(ref _name, value);
    }

    private DateTime _birthday;
    public DateTime Birthday
    {
        get => _birthday;
        set => Set(ref _birthday, value);
    }
}
```


See also: [ViewModel 📖](https://github.com/mrousavy/Jellyfish/wiki/📝-View-Models), [Observable Object 📖](https://github.com/mrousavy/Jellyfish/wiki/🔗-Observable-Objects)
