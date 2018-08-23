The [`IFeed<T>`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Feeds/IFeed.cs) interface declares a basic feed that can be used to **notify any subscribers in this feed about sudden changes within the application domain** in realtime. (Implementation: [`Feed<T>`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Feeds/Feed%7BT%7D.cs))

As this class is generic, you can use any type you want. Each type `TMessage` has it's own feed, so `IFeed<string>` and `IFeed<int>` will never interfere each other.

### Subscribe
To **subscribe to a feed**, implement the [`INode<T>`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Feeds/INode%7BT%7D.cs) interface and call the [`Subscribe()`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Extensions/FeedExtensions.cs#L12) extension method:

```cs
class CustomViewModel : INode<NotifyReason>
{
    public CustomViewModel
    {
        this.Subscribe();
    }

    public void MessageReceived(NotifyReason reason)
    { ... }
}
```

> For each `INode<T>` a [weak reference](https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/weak-references) is maintained and removed if the `INode<T>` instance is garbage collected. You can manually unsubscribe aswell using the [`Unsubscribe()`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Extensions/FeedExtensions.cs#L22) extension method.

If there are **multiple feeds** you want to subscribe to, you must **explicitly declare the generic type** on the `Subscribe()` call:

```cs
class CustomViewModel : INode<NotifyReason>, INode<NewUser>
{
    public CustomViewModel
    {
        this.Subscribe<NotifyReason>();
        this.Subscribe<NewUser>();
    }

    public void MessageReceived(NotifyReason reason)
    { ... }
    public void MessageReceived(NewUser newUser)
    { ... }
}
```

> There is no polymorphism when notifying feeds, so when notifying `Feed<string>`, the base type(s) (in this case `Feed<object>`) will not be notified. You can explicitly notify base feeds by specifying the generic type: `Feed.Notify<object>("string notification")`

### Notify
To notify all subscribers, use the static [`Notify`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Feeds/Feed.cs#L13) function:
```cs
Feed.Notify(NotifyReason.RefreshView);
```

> The `Feed<T>` instance can also be accessed using the [`Feed<T>.Instance`](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Feeds/Feed%7BT%7D.cs#L29) singleton property.

<br />
<br />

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
class UserListViewModel : INode<NewUser>
{
    ...
    void MessageReceived(NewUser newUser)
    {
        Users.Add(newUser.User);
    }
}
```

Result:

![Demo Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/demo_feeds.png)
