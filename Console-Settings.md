### Overview

This package offers a variety of settings for you to customize and configure the console to fit your needs. You can access the settings by navigating to **Window > Developer Console > Settings**. This will create a new ScriptableObject in your project directory at `Assets/Developer Console/Resources/ConsoleSettings.asset`. Feel free to move the ScriptableObject around to suit your needs—it will automatically be located at runtime—just make sure you always keep it inside of a Resources folder so that it can be loaded in your built game. For more information on Unity resources, see [the Unity manual](https://docs.unity3d.com/ScriptReference/Resources.html).

This page serves as an overview of all of the console's settings and what each setting does. Additionally, you can hover over any field in the settings window to get a brief description of that setting.

### Settings

#### General Settings

Setting Name | API Name | Description
------------ | ------------- | -------------
Enabled | `ConsoleSettings.EnableConsole` | Determines if/when the console is enabled. For instance, if set to `Always`, the console will always be enabled; if set to `Editor Only`, the console will be enabled in the editor but not in the built executable. By disabling the console, large portions of the `DeveloperConsole.*` API are disabled.
Open Key | `ConsoleSettings.ConsoleOpenKey` | The [KeyCode](https://docs.unity3d.com/ScriptReference/KeyCode.html) that can be used to open/close the console by default. Set to [KeyCode.None](https://docs.unity3d.com/ScriptReference/KeyCode.None.html) to disable this behavior. The console can be manually opened/closed by calling `DeveloperConsole.Open()` and `DeveloperConsole.Close()` as well.

