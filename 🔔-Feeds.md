The [`IFeed<T>`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/IFeed.cs) interface declares a basic feed that can be used to notify any subscribers in this feed about sudden changes within the application domain in realtime. (Implementation: [`MessageFeed<T>`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/MessageFeed.cs))

As this class is generic, you can use any type you want. Each type `TMessage` has it's own feed, so `MessageFeed<string>` and `MessageFeed<int>` will never interfere each other.

To get the feed for the given type, use the `Feed` property:

```cs
var feed = MessageFeed<string>.Feed;
```

On this feed, you can send and receive simultaneously:
```cs
feed.MessageReceived += OnMessageReceived;
feed.Notify("Hello world!");
```

To access all previous messages sent in this `Feed<T>`, use the `Messages` list:
```cs
foreach (var message in feed.Messages)
{
    Console.WriteLine(message);
}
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
var feed = MessageFeed<NewUser>.Feed;
feed.Notify(new NewUser(DateTime.Now, createdUser));
```

User-List Window:
```cs
var feed = MessageFeed<NewUser>.Feed;
feed.MessageReceived += OnMessageReceived;
// ...
void OnMessageReceived(NewUser newUser)
{
    Users.Add(newUser.User);
}
```

Result:

![Demo Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/demo_feeds.png)