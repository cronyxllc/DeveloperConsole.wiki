### Overview

While the DeveloperConsole is not a parsing library, per se, it does provide some rudimentary tools to allow you to parse command line arguments without any external dependencies. When you parse arguments with this package, you will typically be doing one of two things: either you will be parsing the arguments manually using string manipulation, or you will be using the built-in parser which parses (annotated) method parameters using a `getopt` style syntax. The former is usually more difficult to implement than the latter, but allows for more complex and customizable command line syntaxes. This page will serve as a starting point, discussion, and documentation of both methods.

### Parsing arguments manually

Parsing arguments manually from the raw input passed to the console provides the greatest flexibility when creating your own commands, but will typically take more work than having the console do it for you using the automatic parser. To parse arguments arguments manually, you must either:

* Create a class that implements `IConsoleCommand`, mark it with the `CommandAttribute`, and perform manual parsing in the `IConsoleCommand.Invoke` method using the supplied `data` string, as described in [this article](../Console-Commands#commandattribute-applied-to-iconsolecommand-instances).
* Register a delegate or lambda expression to parse the command line input using `DeveloperConsole.RegisterCommand(string, Action<string>, string, help)` and perform manual parsing in the passed `Action<string>`, as described [here](../Console-Commands#dynamically-register-a-command-that-parses-arguments-manually).

Either of the two methods will achieve the same result. Both involve passing the raw input to a method (either `IConsoleCommand.Invoke` or an `Action<string>`) to be parsed. The string that is passed to these methods corresponds to the raw input that appears after the command name, with leading and trailing whitespace removed. For example, the console would generate the following raw input strings for a command with name `command`:

<ul>
    <li><code>$ command foobar</code> &rarr; <code>"foobar"</code></li>
    <li><code>$ "     command    " foobar</code> &rarr; <code>"foobar"</code></li>
    <li><code>$ command&nbsp;&nbsp;&nbsp;&nbsp;foo&nbsp;&nbsp;&nbsp;bar&nbsp;&nbsp;&nbsp;&nbsp;</code> &rarr; <code>"foo&nbsp;&nbsp;&nbsp;bar"</code></li>
    <li><code>$ command 'foo bar'</code> &rarr; <code>"'foo bar'"</code></li>
</ul>

Once the raw input has been passed along to the method that parses it, it is up to the callee to handle it, generate error messages for bad input, etc. For simple commands that take an arbitrary number of whitespace-separated arguments and group sections of text surrounded by quotes together, `DeveloperConsole.SplitArgs` can be used to separate the input string into an array of string arguments, as described below.

#### The `SplitArgs` Method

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
