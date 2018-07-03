<p align="center">
  <img src="https://github.com/mrousavy/Jellyfish/raw/master/Images/jellyfish.png" height="120" />
  <h3 align="center">Jellyfish Wiki</h3>
  <blockquote align="center">
  	<p align="center">
  		An incredibly <strong>light</strong> and type safe <strong>MVVM library</strong> for .NET WPF, Silverlight, Xamarin and UWP
	</p>
	<p align="center">
		This wiki shows usage of the <strong>Jellyfish</strong> framework. Use the right navigation bar for accessing the pages.
	</p>
    </blockquote>
    <h3 align="center">
        <a href="https://github.com/mrousavy/Jellyfish/wiki/Getting-started">Getting Started 📖</a>
    </h3>
</p>

**Jellyfish** aims to **eliminate boilerplate MVVM** code (such as [commands](https://github.com/mrousavy/Jellyfish/wiki/⚡-Commands), [`INotifyPropertyChanged`](https://github.com/mrousavy/Jellyfish/wiki/🔗-Observable-Objects), ..) as much as possible, while providing additional functionality such as [application preferences](https://github.com/mrousavy/Jellyfish/wiki/⚙️-Preferences), [message feeds](https://github.com/mrousavy/Jellyfish/wiki/🔔-Feeds) and more.


## Results

#### With Jellyfish
```cs
public class LoginViewModel : ViewModel
{
    private User _user;
    public User User
    {
        get => _user;
        set => Set(ref _user, value);
    }
}
```

#### Without Jellyfish

```cs
public class LoginViewModel : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler PropertyChanged;

    protected virtual void OnPropertyChanged(string propertyName)
    {
          PropertyChangedEventHandler handler = PropertyChanged;
          if (handler != null)
          {
              handler(this, new PropertyChangedEventArgs(propertyName));
          }
    }

    private string _username;
    public string Username
    {
        get
	{
	    return _username;
	}
	set
	{
	    _username = value;
	    OnPropertyChanged("Username");
	}
    }
}
```