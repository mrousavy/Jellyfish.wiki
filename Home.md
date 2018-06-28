<p align="center">
  <img src="https://github.com/mrousavy/Jellyfish/raw/master/Images/jellyfish.png" height="120" />
  <h3 align="center">Jellyfish Wiki</h3>
  <p align="center">
	<a class="badge-align" href="https://www.codacy.com/app/mrousavy/Jellyfish?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=mrousavy/Jellyfish&amp;utm_campaign=Badge_Grade"><img src="https://api.codacy.com/project/badge/Grade/b677d8c1fa194835b42b7b6266a39b6b"/></a>
	<a href="https://ci.appveyor.com/project/mrousavy/jellyfish/"><img src="https://ci.appveyor.com/api/projects/status/o7nxq777rlqmr082?svg=true" alt="AppVeyor badge"></a>
	<a href="https://www.nuget.org/packages/Jellyfish/"><img src="https://img.shields.io/nuget/dt/Jellyfish.svg" alt="NuGet downloads badge"></a>
  </p>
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

## Results

#### With Jellyfish
```cs
public class LoginViewModel : ObservableObject
{
    [Property]
    public string Username { get; set; }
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