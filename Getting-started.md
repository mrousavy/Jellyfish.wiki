<p align="center">
  <img src="https://github.com/mrousavy/Jellyfish/raw/master/Images/jellyfish.png" height="120" />
  <h3 align="center">Jellyfish Wiki</h3>
  <blockquote align="center">
  	<p align="center">
  		<strong>Jellyfish</strong> aims at being a very simplistic yet powerful MVVM backbone.
        </p>
        <p align="center">
                This guide should get you started with <strong>Jellyfish</strong> in little to no time.
        </p>
  </blockquote>
</p>

<br/>

📦 You can also use the [Jellyfish Visual Studio Extension 📖](https://github.com/mrousavy/Jellyfish/wiki/Jellyfish-VSIX) to **create a new MVVM project using Jellyfish**! If you do _not_ want to use the extension, follow this quickstart guide to get Jellyfish MVVM ready for your project:

<br/>

### 1. Install

Jellyfish is on [NuGet](https://www.nuget.org/packages/Jellyfish/):
```pm
PM> Install-Package Jellyfish
```

### 2. Follow the MVVM pattern
For each View _(Window, Control, ..)_, create the corresponding **Model**, **View** and **ViewModel**:

##### Model
```cs
class UserListModel : Model
{ ... }
```

##### View
```xaml
<Window ...>
    <ListView ItemsSource="{Binding Users}" />
</Window>
```

##### ViewModel
```cs
class UserListViewModel : ViewModel
{
    private ObservableCollection<User> _users;
    public ObservableCollection<User> Users
    {
        get => _users;
        set => Set(ref _users, value);
    }
}
```
> See [Models 📖](https://github.com/mrousavy/Jellyfish/wiki/📝-Models) and [View Models 📖](https://github.com/mrousavy/Jellyfish/wiki/📝-View-Models)

### 3. Additional Observable Objects
Every object with properties that need to be observed for changes needs to implement the [`ObservableObject`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/ObservableObject.cs) class:

```cs
class User : ObservableObject
{ ... }
```
> See [Observable Objects 📖](https://github.com/mrousavy/Jellyfish/wiki/🔗-Observable-Objects)

### 4. Commands
The [`RelayCommand`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/RelayCommand.cs) is an [`ICommand`](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) implementation.

```cs
ICommand LoginCommand = new RelayCommand(LoginAction);
// ...
void LoginAction(object parameter)
{ ... }
```
> See [Commands 📖](https://github.com/mrousavy/Jellyfish/wiki/⚡-Commands)

### 5. Message Feeds
The [`IFeed<T>`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Feeds/IFeed.cs) allows notifying any subscribers in this feed about sudden changes within the application domain in realtime.

```cs
class CustomViewModel : INode<NotifyReason>
{
    public CustomViewModel
    {
        this.Register();
    }

    public void MessageReceived(NotifyReason reason)
    { ... }
}

Feed.Notify(NotifyReason.RefreshView);
```

> See [Feeds 📖](https://github.com/mrousavy/Jellyfish/wiki/🔔-Feeds)
