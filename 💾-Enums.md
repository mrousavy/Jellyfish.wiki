The enum binding source extension allows for better binding support on enums.

Just use the [EnumBindingSource extension](https://github.com/mrousavy/Jellyfish/blob/master/src/Jellyfish/Extensions/EnumBindingSourceExtension.cs) to bind an enum to any `ItemsSource`:
```xaml
<ComboBox ItemsSource="{Binding Source={jellyfish:EnumBindingSource {x:Type local:Status}}}"
	  SelectedItem="{Binding SelectedStatus}" />
```

It even allows [Description](https://msdn.microsoft.com/en-us/library/system.componentmodel.descriptionattribute(v=vs.110).aspx) support:
```cs
[TypeConverter(typeof(EnumDescriptionTypeConverter))]
enum Status
{
    [Description("Everything went fine")]
    Ok,
    [Description("Everything went horribly wrong")]
    Error
}
```

Result:

![Demo Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/demo_enums.png)
