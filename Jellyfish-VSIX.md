<h1 align="center">📦</h1>

The **Jellyfish Visual Studio Extension** (VSIX) provides easy to use **project templates** for creating an MVVM project using Jellyfish, aswell as **item templates** for creating Views or Windows using a backing ViewModel and Model.

The Visual Studio Extension can be downloaded on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=mrousavy.jellyfishvsix) and works with Visual Studio 2017+.

<a href="https://marketplace.visualstudio.com/items?itemName=mrousavy.jellyfishvsix"><img src="https://img.shields.io/vscode-marketplace/v/mrousavy.jellyfishvsix.svg" alt="Visual Studio Marketplace Badge"></a>

### Jellyfish Project
You can create new MVVM Projects using Jellyfish by clicking **File** > **New** > **Project** and selecting the "**Jellyfish MVVM Project**" under the Category **Visual C#** > **Jellyfish**

![New Project Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/vsix_project.png)

<br/>

This will create a new WPF Project with an `IInjector` [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) instance (See [Dependency Injection 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%92%89-Dependency-Injection), an empty `Preferences` file (See [Preferences 📖](https://github.com/mrousavy/Jellyfish/wiki/%E2%9A%99%EF%B8%8F-Preferences)), a View-Model Locator (See [View-Model Locator 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%94%8D-View-Model-Locator)) and a default Main Window including Model and ViewModel (See [Models 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%93%9D-Models) and [View Models 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%93%9D-View-Models))

![Project Structure Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/vsix_project_structure.png)

<br/>

### Item Templates
Create new MVVM Views by **right-clicking the Project**, **Add** > **New Item** and selecting the "**Jellyfish MVVM UserControl View**" or "**Jellyfish MVVM Window View**" under the Category **Visual C#** > **Jellyfish**.

![New MVVM View Screenshot](https://raw.githubusercontent.com/mrousavy/Jellyfish/master/Images/vsix_item.gif)

> Enter a name this View can be described as without a "View", "Control" or "Window" suffix, for example: `User`

The **VSIX** will create a new folder for this View, and create the corresponding **Model**, **ViewModel** and **View** (Window or UserControl).

⚠️ Make sure to add the **ViewModel** to the **ViewModelLocator**, otherwise the **View** will not be able to set the `DataContext` (See [View-Model Locator 📖](https://github.com/mrousavy/Jellyfish/wiki/%F0%9F%94%8D-View-Model-Locator)) ⚠️


<br/>

> The Source code for the Visual Studio Extension can be found under [`/vsix/`](https://github.com/mrousavy/Jellyfish/tree/master/vsix).
