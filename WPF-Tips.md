<h1 align="center">💡</h1>

A small collection of useful tips for WPF

* Use the **Jellyfish Visual Studio Extension** for MVVM Project/UserControl/Window templates: [Wiki 📖](https://github.com/mrousavy/Jellyfish/wiki/Jellyfish-VSIX)
* Use a **code snippet** for creating `ObservableObject`/`ViewModel` **properties** using the `Set()` function: [Wiki 📖](https://github.com/mrousavy/Jellyfish/wiki/ReSharper-NPP-Template)
* Use the **enum binding source extension** for binding an `ItemSource` to an **enum**: [Wiki 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%92%BE-Enums)
* Create **Data Templates** to **automatically bind Views to ViewModels**: [Wiki 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%93%9D-View-Models#data-templates)
* Use a **design-time ViewModel** either by setting `d:DesignInstance` to your class (or a subclass with a default constructor only for design time), or by setting `d:IsDesignTimeCreatable` to `false` to let WPF create an instance for you: [Web 🌐](http://jack.ukleja.com/ddesigninstance-in-depth/)
* Use a **Property Changed Analyzer** extension for automatically detecting missing `Set()` invokations and more: [Repository :octocat:](https://github.com/DotNetAnalyzers/PropertyChangedAnalyzers)