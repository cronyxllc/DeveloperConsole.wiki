## Overview

While the DeveloperConsole is not a parsing library, per se, it does provide some rudimentary tools to allow you to parse command line arguments without any external dependencies. When you parse arguments with this package, you will typically be doing one of two things: either you will be parsing the arguments manually using string manipulation, or you will be using the built-in parser which parses (annotated) method parameters using a `getopt` style syntax. The former is usually more difficult to implement than the latter, but allows for more complex and customizable command line syntaxes. This page will serve as a starting point, discussion, and documentation of both methods.

## Parsing arguments manually

### Introduction

Parsing arguments manually from the raw input passed to the console provides the greatest flexibility when creating your own commands, but will typically take more work than having the console do it for you using the automatic parser. To parse arguments arguments manually, you must either:

* Create a class that implements `IConsoleCommand`, mark it with the `CommandAttribute`, and perform manual parsing in the `IConsoleCommand.Invoke` method using the supplied `data` string, as described in [this article](Console-Commands#commandattribute-applied-to-iconsolecommand-instances).
* Register a delegate or lambda expression to parse the command line input using `DeveloperConsole.RegisterCommand(string, Action<string>, string, help)` and perform manual parsing in the passed `Action<string>`, as described [here](Console-Commands#dynamically-register-a-command-that-parses-arguments-manually).

Either of the two methods will achieve the same result. Both involve passing the raw input to a method (either `IConsoleCommand.Invoke` or an `Action<string>`) to be parsed. The string that is passed to these methods corresponds to the raw input that appears after the command name, with leading and trailing whitespace removed. For example, the console would generate the following raw input strings for a command with name `command`:

<ul>
    <li><code>$ command foobar</code> &rarr; <code>"foobar"</code></li>
    <li><code>$ "     command    " foobar</code> &rarr; <code>"foobar"</code></li>
    <li><code>$ command&nbsp;&nbsp;&nbsp;&nbsp;foo&nbsp;&nbsp;&nbsp;bar&nbsp;&nbsp;&nbsp;&nbsp;</code> &rarr; <code>"foo&nbsp;&nbsp;&nbsp;bar"</code></li>
    <li><code>$ command 'foo bar'</code> &rarr; <code>"'foo bar'"</code></li>
</ul>

Once the raw input has been passed along to the method that parses it, it is up to the callee to handle it, generate error messages for bad input, etc. For simple commands that take an arbitrary number of whitespace-separated arguments and group sections of text surrounded by quotes together, `DeveloperConsole.SplitArgs` can be used to separate the input string into an array of string arguments, as described below.

### The `SplitArgs` Method

```csharp
string[] DeveloperConsole.SplitArgs(string input, (char Beginning, char Ending)[] groupingChars);
string[] DeveloperConsole.SplitArgs(string input) => DeveloperConsole.SplitArgs(input, new[] { ('"', '"'), ('\'', '\'') });
```

`SplitArgs` will split a raw input string into an array of command line arguments, as might be typical of a Bash or Windows shell. Arguments are separated from one another by whitespace, and text surrounded by any of several pairs of grouping symbols are treated as a single argument. Calling `DeveloperConsole.SplitArgs(string, (char Beginning, char Ending)[])` allows the caller to specify an array of pairs of grouping symbols to be used; if `groupingChars` is null, an empty array is used instead. The `DeveloperConsole.SplitArgs(string)` overload uses the single `'` and double `"` quotes as grouping symbols by default.

The following examples show the return value of the `SplitArgs` function for various string inputs, and serve to demonstrate the behavior of the function.

<ul>
    <li><i>Arguments are separated by whitespace</i><br><code>SplitArgs("Foo Bar Baz")</code> &rarr; <code>string[] {"Foo", "Bar", "Baz"}</code></li>
    <li><i>Text surrounded by grouping symbols is treated as a single argument</i><br><code>SplitArgs("'Foo Bar Baz'")</code> &rarr; <code>string[] {"Foo Bar Baz"}</code></li>
    <li><i>Arguments, whether surrounded by grouping symbols or not, must be separated by whitespace to be considered distinct.</i><br><code>SplitArgs("'Foo Bar' Baz")</code> &rarr; <code>string[] {"Foo Bar", "Baz"}</code></li>
    <li><i>Grouping characters that are unclosed will include up to the end-of-line as part of their argument.</i><br><code>SplitArgs("'Foo Bar Baz")</code> &rarr; <code>string[] {"Foo Bar Baz"}</code></li>
    <li><i>Only the outermost set of grouping characters is considered when splitting arguments.</i><br><code>SplitArgs("'Foo [Bar Baz]'", new[] {('\'', '\''), ('[', ']')})</code> &rarr; <code>string[] {"Foo [Bar Baz]"}</code></li>
    <li><i>Arguments not separated by whitespace, even if surrounded by grouping symbols, are combined together.</i><br><code>SplitArgs("Foo'Bar'")</code> &rarr; <code>string[] {"FooBar"}</code></li>
    <li><i>Grouping symbols can be escaped using a backslash symbol</i><br><code>SplitArgs("'Foo\\'Bar'")</code> &rarr; <code>string[] {"Foo'Bar"}</code></li>
</ul>

After calling `SplitArgs`, the indices along the original string where arguments were split can be obtained by iterating through `DeveloperConsole.SplitPositions`:

```csharp
IReadonlyList<int> DeveloperConsole.SplitPositions { get; }
```
After splitting a string with `SplitArgs`, `SplitPositions` will contain a list of integers whose length is equal to the length of the array returned by `SplitArgs`. The first integer in `SplitPositions` represents to the index along the original input string immediately after the first argument. The second integer in `SplitPositions` corresponds to the index immediately after the second argument, and so on. This means that the last element of `SplitPositions` will be equal to the length of the original input string. Refer to the following for an example of the value of `SplitPositions` after calling `SplitArgs`.

<pre lang="csharp">
string[] args = DeveloperConsole.SplitArgs("foo bar 'baz qux' 'quuz \\' qux'");

// args = {"foo", "bar", "baz qux", "quuz ' qux"};

IReadonlyList&lt;int&gt; splitPositions = DeveloperConsole.SplitPositions;

// splitPositions = { 3, 7, 17, 31 }
//
// foo bar 'baz qux' 'quuz \' qux'
//    ^   ^         ^             ^
//    |   |         |             |
//    3   7         17            31
//
</pre>

### Techniques for manual parsing

If you plan to parse command line arguments manually, the world is your oyster. Feel free to use the above `SplitArgs` function, or implement whatever kind of parser, syntax, or grammar that fits your particular needs. Additionally, you may consider using an existing command line parsing library, such as the popular [Command Line Parser for C#](https://github.com/commandlineparser/commandline).

## Parsing arguments automatically

### Introduction

Command line arguments can be parsed automatically using a simple `getopt`-style syntax. To utilize automatic parsing, either:

* Mark a static method with a `CommandAttribute`
* Register a method delegate or anonymous lambda expression to the console using `DeveloperConsole.RegisterCommand` as described [in this article](Console-Commands#dynamically-register-a-command-that-parses-arguments-automatically).

The console will automatically generate usage and help information for your command by examining the supplied method's parameter types. For instance, the following function marked with a `CommandAttribute` would generate a command that parses a `Vector3`, a `string`, and a `float`.

```csharp
using Cronyx.Console.Commands;
using UnityEngine;

[Command("my-command")]
public static void MyCommand(Vector3 v, string s, float f)
{
    // Implement command here
}
```

Entering `$ help my-command` to the console would print out the following, auto-generated usage information:

```
$ help my-command
usage: my-command v s f
Format:
    v        Vector3        (x y z)
    s        string
    f        float
```

and the command might be called like so: `$ my-command (1 2 3) "hello world" 1.0`. More complicated commands, with optional parameters, flags, and switches, can be generated by annotating each of the command's parameters with either a `PositionalAttribute` or `SwitchAttribute`, like so (transcluded from [this article](Console-Commands#commandattribute-applied-to-static-methods):

```csharp
using Cronyx.Console.Commands;
using UnityEngine;

[Command("showcase", Description = "Showcases the flexibility of the command parser.")]
public static void CustomCommand(
    [Positional(Description = "The first positional parameter", Meta = "FOO")] Vector3 posOne,
    [Positional(Description = "The second positional parameter", Max = 4, Meta = "BAR", Optional = true)] IEnumerable<string> posTwo,
    [Switch('a', LongName = "flag", Description = "A flag parameter")] bool flag,
    [Switch('b', LongName = "switch", Description = "A switch parameter", Meta = "STR")] string @switch
    )
{
    // Command implementation
}
```

which generates the following usage and help information:

```
$ help showcase
showcase: Showcases the flexibility of the command parser

usage: showcase FOO [BAR] [-a] [-b STR]
Format:
    FOO            Vector3                (x y z)
    BAR            IEnumerable<string>    [foo bar ...]
    STR            string                 

Mandatory Parameters:
    FOO            The first positional parameter

Optional Parameters:
    BAR            The second positional parameter
                   Can have at most 4 elements
    -a, --flag     A flag parameter
    -b, --switch   A switch parameter
```

The rest of this section is devoted to explaining and documenting the automatic parameter parser implemented by this package. 

### Positional Parameters

Positional parameters are command line parameters that are not preceded by a switch or flag, such as `-f` or `--switch`. They are identified based on their relative position to other command line parameters. By default, all parameters are considered positional unless they are marked with a `SwitchAttribute`. 