# Commands
The [`RelayCommand`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/RelayCommand.cs) is an [`ICommand`](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) implementation.

Allowing any parameter with [`CanExecute`](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand.canexecute(v=vs.110).aspx) always true:
```cs
ICommand LoginCommand = new RelayCommand(LoginAction);
// ...
void LoginAction(object parameter)
{
    // Login button clicked
}
```

Allowing only parameters of type `MyObject`:
```cs
ICommand LoginCommand = new RelayCommand<MyObject>(LoginAction);
// ...
void LoginAction(MyObject parameter)
{
    // Login button clicked
}
```

Custom [`CanExecute`](https://msdn.microsoft.com/en-us/library/system.windows.input.icommand.canexecute(v=vs.110).aspx):
```cs
ICommand LoginCommand = new RelayCommand<MyObject>(LoginAction, CanExecute);
// ...
bool CanExecute(MyObject parameter)
{
    return parameter.SomeValue == true;
}
```
> Be sure to call [`RaiseCanExecuteChanged`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/RelayCommand.cs#L65)