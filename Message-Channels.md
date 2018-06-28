The [`MessageChannel`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/MessageChannel.cs) allows sending objects within the current application domain.

As this class is generic, you can use any type you want. Each type `TMessage` has it's own channel, so `MessageChannel<string>` and `MessageChannel<int>` will never interfere each other.

To get the channel for the given type, use the `Channel` property:

```cs
var channel = MessageChannel<string>.Channel;
```

On this channel, you can send and receive simultaneously:
```cs
channel.MessageReceived += OnMessageReceived;
channel.Notify("Hello world!");
```


### Example
For example, an application has two windows:
* Users-List: A list of all registered users
* Create-User: Allows creation of new user

Upon user creation, the user-list window has to be updated.

For this, a class containing the user-creation results needs to be defined:
```cs
class NewUser
{
    DateTime CreatedAt { get; }
    User User { get; }
}
```

Create-User Window:
```cs
var channel = MessageChannel<NewUser>.Channel;
channel.Notify(new NewUser(DateTime.Now, createdUser));
```

User-List Window:
```cs
var channel = MessageChannel<NewUser>.Channel;
channel.MessageReceived += OnMessageReceived;
// ...
void OnMessageReceived(NewUser newUser)
{
    Users.Add(newUser.User);
}
```

Result:

![Demo Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/demo_channels.png)