## Overview

When using the DeveloperConsole package, you will at some point want to write output to the console. The DeveloperConsole API provides support for basic log, warning, and error messages, as well as support for outputting custom images and media through the `DeveloperConsole.AppendEntry` method, described below. In addition, any output from the Unity console will be logged to the in-game developer console by default, unless you tell it not to inside the [console settings](Console-settings).

## Text Output

Three methods are provided to log text to the console:

```csharp
public static void DeveloperConsole.Log(object message);
public static void DeveloperConsole.LogWarning(object message);
public static void DeveloperConsole.LogError(object message);
```

The string form (i.e. `message.ToString()`) of the given message will be taken and logged to the console in a white color (`Log`), amber color (`LogWarning`), or red color (`LogError`). These colors can be customized in the [console settings](Console-settings). Additionally, variants of these functions are provided for formatted strings:

```csharp
public static void DeveloperConsole.LogFormat(string format, params object[] args);
public static void DeveloperConsole.LogWarningFormat(string format, params object[] args);
public static void DeveloperConsole.LogErrorFormat(string format, params object[] args);
```

and can be used like so:

```csharp
using Cronyx.Console;

DeveloperConsole.LogFormat("{0} {1}!", "Hello", "World");

// Prints "Hello World!" to the console.
```

## Custom Output

Virtually any user-created output, such as an image, video, or color picker, can be logged to the console by creating a custom `ConsoleEntry` class for that ouptut. `ConsoleEntry` is an abstract [`MonoBehaviour`](https://docs.unity3d.com/ScriptReference/MonoBehaviour.html) that defines an arbitrary entry to the console. 

Creating your own `ConsoleEntry` and logging it to the console is a three-step process:

1. Create a class extending `ConsoleEntry` that optionally overrides one or more of the virtual methods described below.
2. Create a prefab whose root `GameObject` has your `ConsoleEntry` component attached.
3. Pass this prefab to `DeveloperConsole.AppendEntry` to instantiate it and return an instance of your `ConsoleEntry` component.

The rest of this article will demonstrate this procedure by creating a `ConsoleEntry` that takes and logs a screenshot to the console.

### Extending `ConsoleEntry`

In order to create a `ConsoleEntry` that logs a screenshot to the console, we will override several of the virtual methods provided by `ConsoleEntry` to take and display a screenshot. Refer to the following source code:

```csharp
public class ScreenshotEntry : ConsoleEntry {
    
}
```