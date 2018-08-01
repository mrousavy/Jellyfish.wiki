The [`IFeed<T>`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/Feeds/IFeed.cs) interface declares a basic feed that can be used to notify any subscribers in this feed about sudden changes within the application domain in realtime. (Implementation: [`Feed<T>`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/Feeds/Feed%7BT%7D.cs))

As this class is generic, you can use any type you want. Each type `TMessage` has it's own feed, so `IFeed<string>` and `IFeed<int>` will never interfere each other.

To get the feed for the given type, use the [`Instance`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/Feeds/Feed%7BT%7D.cs#L26) property:

```cs
var feed = Feed<string>.Instance;
```

On this feed, you can send and receive simultaneously:
```cs
feed.MessageReceived += OnMessageReceived;
feed.Notify("Hello world!");
```

> You can also use the static [`Feed::Notify`](https://github.com/mrousavy/Jellyfish/blob/master/Jellyfish/Feeds/Feed.cs#L13) function to notify a feed without having a reference

To access all previous messages sent in this `IFeed<T>`, use the `Messages` list:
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
Feed.Notify(new NewUser(DateTime.Now, createdUser));
```

User-List Window:
```cs
var feed = Feed<NewUser>.Instance;
feed.MessageReceived += OnMessageReceived;
// ...
void OnMessageReceived(NewUser newUser)
{
    Users.Add(newUser.User);
}
```

Result:

![Demo Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/demo_feeds.png)