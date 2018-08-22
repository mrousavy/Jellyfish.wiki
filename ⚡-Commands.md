The [`RelayCommand`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/RelayCommand.cs) is an [`ICommand`](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) implementation.


### RelayCommand

For example, a button's `Command` property can bind to an `ICommand`:
```xaml
<Window ...>
    <Button Command="{Binding LoginCommand}" />
</Window>
```

Initialize the `ICommand` with a non-generic `RelayCommand` instance and the given action/callback:
```cs
class LoginViewModel
{
    private ICommand _loginCommand;
    public ICommand LoginCommand
    {
        get => _loginCommand;
        set => Set(ref _loginCommand, value);
    }

    public LoginViewModel()
    {
        LoginCommand = new RelayCommand(LoginAction);
    }

    void LoginAction(object parameter)
    {
        // Login button clicked
    }
}
```

### Parameterized

Next to the `Command` binding, most controls also support supplying additional command parameters:
```xaml
<Window ...>
    <Button Command="{Binding LoginCommand}" CommandParameter="{Binding Text, ElementName=UsernameTextBox}" />
</Window>
```

Initialize as [`RelayCommand<T>`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/RelayCommand%7BT%7D.cs) to only allow `CommandParameter`s of type `T`:
```cs
    // ...
    LoginCommand = new RelayCommand<string>(LoginAction);
    // ...
    void LoginAction(string parameter)
    {
        // Login button clicked
    }
```


### CanExecute

You can also define a custom query ([`CanExecute`](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand.canexecute(v=vs.110).aspx)) to check whether the command is currently able to execute. This requires the parameterized command, as it uses the `parameter` to check for validity. The WPF [`Button`](https://msdn.microsoft.com/en-us/library/system.windows.controls.button(v=vs.110).aspx), for example, gets disabled if `CanExecute` evaluates to `false`.

```cs
    // ...
    LoginCommand = new RelayCommand<string>(LoginAction, CanLogin);  // or use a lambda for CanLogin
    // ...
    bool CanLogin(string parameter)
    {
        return !string.IsNullOrWhitespace(parameter);
    }
```
> [`CanExecuteChanged`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/RelayCommand.cs#L60) will automatically be called when a property changes in the `CanExecute` function
