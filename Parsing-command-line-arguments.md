## Overview

While the DeveloperConsole is not a command line parsing library, per se, it does provide some rudimentary tools to allow you to parse command line arguments without the need for any external tools. When you parse arguments with this package, you will typically be doing one of two things: either you will be parsing the arguments manually using string manipulation, or you will be using the built-in parser which parses (annotated) method parameters using a `getopt` style syntax. The former is usually more difficult to implement than the latter, but allows for more complex and customizable command line syntaxes. This page will serve as a starting point, discussion, and documentation of both methods.

## Parsing arguments manually

### Introduction

Parsing arguments manually from the raw input passed to the console provides the greatest flexibility when creating your own commands, but will typically take more work than having the console do it for you using the automatic parser. To parse arguments arguments manually, you must either:

* Create a class that implements `IConsoleCommand`, mark it with the `CommandAttribute`, and perform manual parsing in the `IConsoleCommand.Invoke` method using the supplied `data` string, as described in [this article](Console-Commands#commandattribute-applied-to-iconsolecommand-instances).
* Register a delegate or lambda expression to parse the command line input using `DeveloperConsole.RegisterCommandManual(string, Action<string>, string, string)` and perform manual parsing in the passed `Action<string>`, as described [here](Console-Commands#dynamically-register-a-command-that-parses-arguments-manually).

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
</pre>

### Techniques for manual parsing

If you plan to parse command line arguments manually, the world is your oyster. Feel free to use the above `SplitArgs` function, or implement whatever kind of parser, syntax, or grammar that fits your particular needs. Additionally, you may consider using an existing command line parsing library, such as the popular [Command Line Parser for C#](https://github.com/commandlineparser/commandline).

## Parsing arguments automatically

### Introduction

Command line arguments can be parsed automatically using a simple `getopt`-style syntax. To utilize automatic parsing, either:

* Mark a static method with a `CommandAttribute`
* Register a method delegate or anonymous lambda expression to the console using `DeveloperConsole.RegisterCommand` as described [in this article](Console-Commands#dynamically-register-a-command-that-parses-arguments-automatically).

The console will automatically generate usage and help information for your command by examining the supplied method's parameter types. The following example showcases this system. Commands can be configured to use optional parameters, flags, and switches, and usage and help information will be automatically generated by inspecting the command's method signature:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;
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

This command generates the following usage and help information:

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

Positional parameters are command line parameters that are not preceded by a switch or flag, such as `-f` or `--switch`. They are identified based on their relative position to one another in the input. By default, all parameters are considered positional unless they are marked with a `SwitchAttribute`. 

The following example showcases a command with three positional arguments: a `Vector3`, a `string`, and a `float`:

```csharp
using Cronyx.Console.Commands;
using UnityEngine;

[Command("test")]
public static void MyCommand(Vector3 v, string s, float f) {
    // Command implementation goes here...
}
```

Requesting help information about this command prints the following:

```
$ help test
usage: test v s f
Format:
    v        Vector3        (x y z)
    s        string
    f        float
```

Notice that the order of the parameters in the help text matches the order of parameters in the original method. You could call this method like so:

```
$ test (1 2 3) "foo bar" 5.0
```

#### Optional positional parameters

Positional parameters are required by default, but can be marked as optional. To make a positional parameter optional, apply a `PositionalAttribute` to it while setting its `Optional` property to `true`. Consider this modified version of the example above:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;
using UnityEngine;

[Command("test")]
public static void MyCommand(
    Vector3 v,
    [Positional(Optional = true)] string s,
    [Positional(Optional = true)] float f)
{
    DeveloperConsole.Log($"v: {v}");
    DeveloperConsole.Log($"s: {s}");
    DeveloperConsole.Log($"f: {f}");
}
```

Notice how the `s` and `f` parameters have been made optional using a `PositionalAttribute`. Querying the help information for this method prints the following output to the console:

```
$ help test
usage: test v [s [f]]
Format:
    v        Vector3        (x y z)
    s        string
    f        float
```

The `s` and `f` parameters are now surrounded by brackets in the command's usage information to indicate that they are optional. Passing the `v` parameter by itself will set the `s` and `f` parameters to their default value (in this case, the value returned by `default(string)` and `default(float)`. See the [C# docs](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/default) for more info on the return value of `default(T)`). Passing the `s` parameter, but not the `f` parameter, will set the `f` parameter to its default value. Consider the following outputs of this command for the following inputs:

```
$ test (1,2,3)
v: (1.0, 2.0, 3.0)
s:
f: 0

$ test (1,2,3) "hello world"
v: (1.0, 2.0, 3.0)
s: "hello world"
f: 0

$ test (1,2,3) "hello world" 5.0
v: (1.0, 2.0, 3.0)
s: "hello world"
f: 5
```

Note that in order to pass the final optional positional parameter (in this case, `f`), all the other optional positional parameters before it must be passed as well (in this case, `s`).

### Switch Parameters

Switch parameters are parameters that are not designated by their position, but instead by a short identifier that starts with dashes, such as `-f` or `--foo`. This identifier precedes the argument that the parameter parses. For instance, a switch for a `Vector3` parameter might look like this: `-v (1 2 3)`. A switch parameter may be identified either by a required one-letter short name, such as `-f` or `-g`, or an optional long name, such as `--foo` or `--my-parameter`. Short names are always preceded by a single dash, while long names are always preceded by two consecutive dashes. 

To mark a parameter as a switch, prefix it with a `SwitchAttribute` and supply a short name for the parameter, like so:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Switch('s')] string s)
{
    DeveloperConsole.Log($"s: {s}");
}
```

Now, the `s` argument may be optionally passed to this method using the `-s` switch:

```
$ test
s:

$ test -s "Hello World!"
s: Hello World!
```

In standard `getopt` style, the argument for a switch parameter may directly follow its short name, sans whitespace:

```
$ test -s"Hello World!"
s: Hello World!
```

#### Supplying a long name

The above example may be modified so that this switch can accept either a short name, `-s`, or a long name, `--string`, by setting the `SwitchAttribute.LongName` property:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Switch('s', LongName = "string")] string s)
{
    DeveloperConsole.Log($"s: {s}");
}
```

Now the `s` parameter may be passed to this command using either the `-s` (short name) or `--string` (long name) identifier:

```
$ test -s "Hello World!"
s: Hello World!

$ test --string "Hello World!"
s: Hello World!
```

Following in the footsteps of GNU's `getopt` extensions, a parameter's argument and long name may be separated by an `=` symbol:

```
$ test --string="Hello World!"
s: Hello World!
```

Long names may include whitespace, but please note that any leading or trailing whitespace in long names will be ignored, and that whitespace *within* a long name will be replaced with dashes (`-`). Two or more whitespace characters appearing consecutively in a long name will be replaced with one dash, not multiple. Consider the following example:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Switch('s', LongName = "   long   name   ")] string s)
{
    DeveloperConsole.Log($"s: {s}");
}
```

The switch parameter used in this command would be referenced using `--long-name`, NOT <code>--&nbsp;&nbsp;&nbsp;long&nbsp;&nbsp;&nbsp;name&nbsp;&nbsp;&nbsp;</code>, <code>--long&nbsp;&nbsp;&nbsp;name</code>, or any other such variation:

```
$ test --long-name "Hello World!"
s: Hello World!

$ test --long   name "Hello World!"
usage: test [-s s]
Try 'help test' for more information.
```

#### Required switch parameters  

By default, switch parameters are optional. If they are not passed with the command, the default value for that parameter will be used instead. For a value type `T`, this corresponds to `default(T)`; for reference types, this is null. To change this behavior and make a switch parameter mandatory, set the `SwitchAttribute.Required` property to `true`, as shown in the following example:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Switch('s', Required = true)] string s)
{
    DeveloperConsole.Log("All good!");
}
```

Marking this parameter as required will disallow the command from being invoked if that parameter is not explicitly present:

```
$ test -s "Hello World!"
All good!

$ test
usage: test -s s
Try 'help test' for more information.
```

### Flag Parameters

Flag parameters are special kinds of switch parameters that represent boolean values. Flag parameters do not have arguments; rather, these parameters are `true` if their flag is present, and `false` otherwise. A `bool` parameter marked with a `SwitchAttribute` will be treated as a flag parameter by default. Consider the following example:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Switch('a')] bool flagOne,
    [Switch('b')] bool flagTwo)
{
    DeveloperConsole.Log($"flagOne: {flagOne}");
    DeveloperConsole.Log($"flagTwo: {flagTwo}");
}
```

This command would produce the following outputs for the following inputs:

```
$ test
flagOne: False
flagTwo: False

$ test -a
flagOne: True
flagTwo: False

$ test -b
flagOne: False
flagTwo: True

$ test -a -b
flagOne: True
flagTwo: True
```

Notice that when a flag is present, its corresponding value is set to `true`; when it is absent, its value is set to `false`. Following `getopt` style, flag parameters can be concatenated together under one dash like so:

```
$ test -ab
flagOne: True
flagTwo: True
```

However, flag parameters may not be concatenated together with switches, as shown in the following example:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Switch('a')] bool flagOne,
    [Switch('b')] bool flagTwo,
    [Switch('c')] string s)
{
    DeveloperConsole.Log($"s: {s}");
}
```

```
$ test -a -b -c "Hello World!"
s: Hello World!

$ test -ab -c "Hello World!"
s: Hello World!

$ test -abc "Hello World!"
usage: test [-a] [-b] [-c s]
Try 'help test' for more information.
```

A flag parameter always denotes a `bool` value. As such, marking them as `Required` or giving them a default value will have no effect on their usage.

#### Treating `bool` as a switch parameter

If you would like to treat a `bool` value as a switch parameter rather than a flag parameter (as it is by default), set the `SwitchAttribute.Flag` property to `false` like so:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Switch('b', Flag = false)] bool notAFlag)
{
    DeveloperConsole.Log($"notAFlag: {notAFlag}");
}
```

The `notAFlag` parameter may now be passed as an ordinary switch parameter that accepts a `bool` argument:

```
$ test -b true
notAFlag: True

$ test -b f
notAFlag: False

$ test
notAFlag: False

$ test -b
usage: test [-b notAFlag]
Try 'help test' for more information.
```

### Order of Parameters

When entered at the command line, switch and flag parameters may be passed in any order, and may go either before, in-between, or after any positional parameters. Additionally, switch and flag parameters may be intermixed among positional parameters in the method signature used to generate a command. For example, the following two methods, while differing in the order of their parameters, produce exactly the same command:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void VersionA (
    string positionalOne,
    string positionalTwo,
    [Switch('a')] string @switch,
    [Switch('b')] bool flag)
{
    DeveloperConsole.Log($"positionalOne: {positionalOne}");
    DeveloperConsole.Log($"positionalTwo: {positionalTwo}");
    DeveloperConsole.Log($"switch: {@switch}");
    DeveloperConsole.Log($"flag: {flag}");
} 

// ... is exactly equivalent to ... 

[Command("test")]
public static void VersionB (
    [Switch('a')] string @switch,
    string positionalOne,
    [Switch('b')] bool flag,
    string positionalTwo)
{
    DeveloperConsole.Log($"positionalOne: {positionalOne}");
    DeveloperConsole.Log($"positionalTwo: {positionalTwo}");
    DeveloperConsole.Log($"switch: {@switch}");
    DeveloperConsole.Log($"flag: {flag}");
}  
```

As stated, switch, flag, and positional parameters may also be intermixed when the command is invoked in the console, as shown in this sample output:

```
$ test foo bar -a baz -b
positionalOne: foo
positionalTwo: bar
switch: baz
flag: True

$ test -a baz foo -b bar
positionalOne: foo
positionalTwo: bar
switch: baz
flag: True

$ test -a baz -b foo bar
positionalOne: foo
positionalTwo: bar
switch: baz
flag: True
```

In instances where a positional parameter may be confused for a switch or flag parameter, and vice versa, this package follows the standard `getopt` practice of allowing double dashes (`--`) to be entered by themselves to the command line input. Any arguments appearing to the right of the `--` will be treated as positional parameters, even if they begin with a dash:

```
$ test -- -a baz
positionalOne: -a
positionalTwo: baz
switch:
flag: False

$ test -a baz -b -- -f --notASwitch
positionalOne: -f
positionalTwo: --notASwitch
switch: baz
flag: True
```

### Adding Metadata to Parameters
In addition to the `Required`, `Optional`, `LongName`, and `Flag` properties (described above), various pieces of metadata can be supplied with the `PositionalAttribute` and `SwitchAttribute` in order to document and configure command parameters. These include default values, metasyntactic names, length restrictions, parameter descriptions, and so on. This section will describe each of these pieces of metadata and give an example of how to use them.

#### Default values

By default, optional parameters that are not specified will be to set to the value of [`default(T)`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/default), where `T` is the type of the parameter in question. This behavior may be overriden by setting the `Default` property of `PositionalAttribute` and `SwitchAttribute`. The value of `Default` is an `object`, and may be set either to a compile-time constant containing an instance of `T`, or a string representation of `T` that may parsed into an instance of `T`, as described below:

<ul>
<li>
<h4>An instance of <code>T</code></h4>
<p><code>Default</code> can be set to a compile-time constant containing an instance of type <code>T</code>. For instance, if <code>T</code> is a <code>float</code>, <code>Default</code> could be set to <code>5.5f</code> or <code>-20f</code>. If <code>T</code> is a <code>string</code>, <code>Default</code> could be set to <code>"foo"</code> or <code>"bar"</code>, and so on. For example, here's a method with one optional positional parameter whose type is <code>int</code> and whose default value is set to <code>17</code>:</p>
<pre lang="csharp">
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
&#9;[Positional(Optional = True, Default = 17)] int value)
{
&#9;DeveloperConsole.Log($"value: {value}");
}
</pre>
<p>This command might be called in the console like so:</p>
<pre>
$ test 50
value: 50<br>
$ test
value: 17
</pre>
<p>If <code>Default</code> is set to a value whose type is unassignable to <code>T</code>, such as setting <code>Default</code> to a <code>float</code> when <code>T</code> is an <code>int</code> or setting <code>Default</code> to <code>null</code> when <code>T</code> is a value type, such as <code>Vector3</code>, then the <code>Default</code> property will be ignored, and the value of <a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/default"><code>default(T)</code></a> will be used instead. The only exception to this rule is when <code>Default</code> is set to a string representation of an instance of type <code>T</code>, as described below.</p>
<p>For parameters with numeric types, such as <code>float</code> or <code>int</code>, it is important to use the proper suffix for that type. For instance, it would not be valid to set <code>Default</code> to a value of <code>20</code> for a <code>float</code> parameter; <code>20f</code> (with the <code>f</code> suffix) must be used instead. For more information on numeric suffixes, see the sections on <a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types#integer-literals">Integer literals</a> and <a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types#real-literals">Real literals</a> in the C# docs.</p>
</li>
<li>
<h4>A string representation of an instance of <code>T</code></h4>
<p>If <code>T</code> is not a <code>string</code> but <code>Default</code> is set to a <code>string</code> value, <code>Default</code> will be treated as a string representation of <code>T</code> and parsed as such. For instance, for a parameter whose type is <code>IEnumerable&lt;int&gt;</code>, <code>Default</code> might be set to <code>"[1 2 3]"</code>, as shown in the following example:</p>
<pre lang="csharp">
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
&#9;[Positional(Optional = True, Default = "[1 2 3]")] IEnumerable&lt;int&gt; value)
{
&#9;foreach (var item in value)
&#9;{
&#9;DeveloperConsole.Log(item);
&#9;}
}
</pre>
<p>The <code>test</code> command would produce the following outputs for the following inputs:</p>
<pre>
$ test [6 7 8]
6
7
8<br>
$ test
1
2
3
</pre>
<p>Notice that when the <code>value</code> parameter is not specified, the value stored in <code>Default</code>, <code>"[1 2 3]"</code>, is parsed into an <code>IEnumerable&lt;int&gt;</code> and used instead. The default parameter is parsed using the parser specified by <code>Parser</code> (<a href="#Setting-a-custom-parameter-parser">see below</a>), or the default parser for <code>T</code> if <code>Parser</code> is not specified.</p>
<p>If the string representation of the default value contains malformed input, <a href="https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/default"><code>default(T)</code></a> will be used instead. Additionally, if multiple string representations appear inside the value of <code>Default</code>, only the first one will be used, assuming it is valid. For example, if <code>Default</code> was set to <code>"[1 2 3] [4 5 6]"</code> for a parameter of type <code>IEnumerable&lt;int&gt;</code>, only the first value appearing within the string representation, <code>"[1 2 3]"</code>, will be parsed and actually used.</p>
<p>String representations of default values are newly parsed each time a command is invoked. For this reason, data contained in default values can be modified inside the command's method body without fear that these modifications will persist between command invocations.</p>
</li>
</ul>

#### Metavariable names

By default, the console will use the parameter's name that appears in the method signature when generating help and usage information. For instance, the following command:

```csharp
using Cronyx.Console.Commands;

[Command("test")]
public static void MyCommand(
    string positional,
    [Switch('o')] string optional)
{
    // Command implementation
}
```

will generate the following help text:

```
$ help test
usage: test positional [-o optional]
Format:
    positional, optional       string
```

Notice how the metavariable names used in the help text, `positional` and `optional`, match the names of the parameters in the method signature. These names can be changed (without changing the parameter name) by setting the `Meta` property of `PositionalAttribute` or `SwitchAttribute` to a short string containing the new name:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Positional(Meta = "FOO")] string positional,
    [Switch('o', Meta = "BAR")] string optional)
{
    // Command implementation
}
```

Querying the usage information for this command prints the following:

```
$ help test
usage: test FOO [-o BAR]
Format:
    FOO, BAR        string
```

`FOO` and `BAR` are now used instead of `positional` and `optional`, respectively. 

Note that when setting metavariable names, the value of the `Meta` property may not contain any whitespace. For instance, `FOO BAR` would be an invalid metavariable name. 

#### Parameter descriptions

To provide better documentation for your commands, you can supply a description for each parameter using the `Description` property of `PositionalAttribute` and `SwitchAttribute`. These descriptions will be shown when help information is requested for your command. For example:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Positional(Description = "A positional parameter")] string positional,
    [Switch('o', Description = "An optional switch parameter")] string optional)
{
    // Command implementation
}
```

will print the following help information:

```
$ help test
usage: test positional [-o optional]
Format:
    positional, optional        string

Mandatory Parameters:
    positional                  A positional parameter

Optional Parameters:
    -o                          An optional switch parameter
```

Notice how the parameter descriptions for the `positional` and `optional` parameters appear beneath any usage/format information. Parameter descriptions for mandatory parameters, such as required positionals and non-optional switches, will appear under the `Mandatory Parameters` heading, while descriptions for optional parameters, such as non-required positionals, optional switches, and flags, will appear under the `Optional Parameters` heading.

#### Length Restrictions

For parameters whose type is or derives from `IEnumerable<T>`, such as `List<T>` or `Dictionary<TKey, TValue>`, a length restriction can be applied to that parameter using the `Min` and `Max` properties of `PositionalAttribute` and `SwitchAttribute`. These properties will require a collection to have at least `Min` number of elements and at most `Max` number of elements. If `Min` or `Max` are not set, those restrictions will not be enforced. For instance, setting `Min` but not `Max` will require the inputted collection to have at least `Min` number of elements, but will not set a limit to the maximum number of elements it can contain. Consider the following command:

```csharp
using Cronyx.Console.Commands;
using Cronyx.Console.Parsing;

[Command("test")]
public static void MyCommand(
    [Positional(Min = 2)] IEnumerable<string> strings,
    [Positional(Min = 3, Max = 5)] List<int> ints,
    [Positional(Max = 5)] Dictionary<string, string> dict)
{
    // Command implementation
}
```

`strings` must contain at least two elements, `ints` may contain between three and five elements, and `dict` may contain up to five key-value pairs. This information will also be displayed in the generated help text for this command:

```
$ help test
usage: test strings ints dict
Format:
    strings        IEnumerable<string>                [foo bar ...]
    ints           List<int>                          [foo bar ...]
    dict           Dictionary<string, string>         {key: value ...}

Mandatory Parameters:
    strings        Must have at least 2 elements
    ints           May have between 3 and 5 elements
    dict           Can have at most 5 elements
```

If `Min` and `Max` are set for a parameter whose type is not or does not derive from `IEnumerable<T>`, they will be ignored. 

#### Setting a custom parameter parser

By default, the parser will use the default `ParameterParser` object to parse the given parameter. To specify that a parameter should be parsed using a custom `ParameterParser`, set the `Parser` property of `PositionalAttribute` or `SwitchAttribute` to the type of that parser. For instance, `[Positional(Parser = typeof(Cronyx.Console.Parsing.Parsers.StringParser))]` When the parameter is parsed from the command line, that parser will be instantiated and used to try to parse a value from the input. 

The following restrictions apply to the type that `Parser` is set to:
* The type may not be null.
* The type must be a subclass of `ParameterParser<T>`.
* The type cannot be an open generic type. For instance, `typeof(IEnumerableParser<string>)` would be a valid parser type, but `typeof(IEnumerableParser<>)` wouldn't.
* The type cannot represent an abstract `ParameterParser<T>`. That is, it must be concrete and instantiable.
* The type must possess an explicit or implicit parameterless constructor, which may or may not be publicly accessible.
* The parser specified by the type must produce a result (in its `ParameterParser<T>.TryParse(ArgumentInput, out T)` method) that exactly matches the parameter type that the attribute is applied to, or a subclass of that type. For instance, if this attribute is applied to a parameter whose type is `IEnumerable<string>`, the parser must produce an `IEnumerable<string>` object or a relevant subclass, such as `List<string>`.

### Supported Parameter Types

The automatic parameter parser supports a rich variety of parameter types by default, such as `int`, `string`, `Vector3`, `List<T>`, and many more. For a detailed list and description of supported parameters, see [this article.](supported-parameter-types).

#### Extending supported parameter types

It is possible to add support for any custom parameter type by extending the `ParameterParser<T>` class with a parser for your custom type, and registering this class to be used as a parser using `Parser.AddParser<T>`. Additionally, the `CompoundParser` class and its generic variants can be used to easily create a parser for simple data types. For more information, see the article on [extending supported parameter types](Extending-supported-parameter-types).