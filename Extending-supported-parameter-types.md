## Extending supported parameter types

### Overview

While the DeveloperConsole supports a wide variety of parameter types as part of its built-in command line parser, you may at some point desire to add support for a custom parameter type. This is a simple two-step process:

1. Create a class that extends `ParameterParser<T>` (or one of its subclasses, such as `CompoundParser` or `AliasParser`) which will handle parsing and returning an instance of your custom type.
2. Register an instance of your `ParameterParser<T>` implementation with the `Parser` class by calling `Parser.AddParser<T>(ParameterParser<T> parser)`, or alternatively `Parser.BindGenericParser(Type genericTypeDefinition, Type parserType)` for parsers that return a result that has generic type arguments.

The rest of this article will explain this process in detail.

### Extending `ParameterParser<T>`

To create a parser for a given type, you extend the abstract `ParameterParser<T>` class or one of its subtypes, such as `CompoundParser` or `AliasParser`. `T` is a type argument which represents the type of the object that your parser will produce. For instance, a parser which parses and returns a `string` might look like this:

```csharp
public class StringParser : ParameterParser<string>
{
    // ...
}
```

Every `ParameterParser<T>` instance possesses the following methods, which may be overridden in a derived class to add specificity to the type it parses:

<table>
<tr>
<th>Method Name</th>
<th>Description </th>
<th>Default Value</th>
</tr>
<tr>
<td><pre lang="csharp">public virtual string GetFormat();</pre></td>
<td>Returns a string representing the complex format of this parameter type. For simple types like <code>string</code> and <code>int</code>, may return null, indicating that the parameter type has no complex format. For types with complex format, returns a template for that format. For instance, <code>IEnumerableParser&lt;T&gt;.GetFormat</code> returns <code>"[foo bar ...]"</code> to indicate that an arbitrary number of objects may be parsed. This string serves to remind users what the format of this object should be when it is entered to the console, and appears in help text when help information for a command is queried using <code>help command</code>.</td>
<td><code>null</code></td>
</tr>

<tr>
<td><pre lang="csharp">public virtual string GetTypeName();</pre></td>
<td>Returns a string representing the formatted type name of this object to appear in help messages. Override in derived classes for parsers with non-standard type names, such as those with generic type arguments. For instance, <code>GetTypeName</code> in <code>IEnumerableParser</code> might look the following: <pre lang="csharp">public override string GetTypeName() => $"IEnumerable&lt;{Parser.GetTypeName&lt;T&gt;()}&gt;";</pre></td>
</tr>
</table>

Parameter parsers can be implemented with varying degrees of complexity, depending on your use case. For simple parsers which combine a series of objects into a result type, extend `CompoundParser<T0, T1, ..., TResult>`. For parsers which convert the result of another parser into a new result type, extend `AliasParser<TBase, TAlias>`. If neither of these options meet your needs, you can implement your own parameter parser with a custom syntax by extending `ParameterParser<T>` and implementing the `TryParse` method.

#### Creating a compound parser

`CompoundParser` offers the simplest and most convenient method to parse a compound type. For instance, consider the following example which shows how to create a parser for a custom `MyData` struct:

```csharp
using Cronyx.Console.Parsing;

public struct MyData {
    public float Float;
    public string String;
    public bool Bool;

    public MyData (float f, string s, bool b)
    {
        Float = f;
        String = s;
        Bool = b;
    }
}

public class MyDataParser : CompoundParser<float, string, bool, MyData> {
    protected override MyData GetResult (float f, string s, bool b) => new MyData(f, s, b);
}
```

`MyDataParser` will now parse and return a `MyData` object from a `float`, `string`, and `bool`, like so:

* `(5.0, "Hello World!", f)` &rarr; `new MyData(5.0f, "Hello World!", false)`
* `(20 foo true)` &rarr; `new MyData(20, "foo", true)`
* `[0 'foo bar' t]` &rarr; `new MyData(0, "foo bar", true)`

The parameter types that the compound parser will parse are specified in its type definition, with the type that it will return coming last (i.e. `CompoundParser<float, string, bool, MyData>`) and the `GetResult` override actually converts these types (i.e. `float`, `string`, `bool`) into the result type (i.e. `MyData`). 

The `CompoundParser` allows some flexibility in its syntax. By default, `CompoundParser` will use parenthesis and brackets as grouping symbols, and elements may be optionally separated by commas (duplicate or leading and trailing commas are not allowed). These grouping symbols and separators can be changed to any other characters:

```csharp
public class MyDataParser : CompoundParser<float, string, bool, MyData> {

    protected override (char Beginning, char Ending)[] GroupingChars => new [] {('{', '}')};
    protected override char Seperator => ';';

    protected override MyData GetResult (float f, string s, bool b) => new MyData(f, s, b);
}

// {5.0; "Hello World!"; f} → new MyData(5.0f, "Hello World!", false)
// {20 foo true} → new MyData(20, "foo", true)
// {0 'foo bar' t} → new MyData(0, "foo bar", true)
```

Additionally, default parameter values can be specified directly in the method signature of `GetResult`. Consider the source code for `Vector3Parser`, a built-in `CompoundParser` instance for [`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html):

```csharp
public class Vector3Parser : CompoundParser<float, float, float, Vector3>
{
    protected override Vector3 GetResult(float t0, float t1, float t2=0.0f) => new Vector3(t0, t1, t2);

    // ...
}

// (1 2 3) → new Vector3(1.0f, 2.0f, 3.0f);
// (1 2) → new Vector3(1.0f, 2.0f, 0.0f);
```

Additionally, parameter values can be validated inside `GetResult`. If an exception is thrown inside `GetResult`, the parser will treat this value as invalid. Consider the source code for `ColorParser`, a built-in `CompoundParser` for [`Color`](https://docs.unity3d.com/ScriptReference/Color.html), which will throw an exception if any of the color components are less than zero or greater than one:

```csharp
public class ColorParser : CompoundParser<float, float, float, float, Color>
{
    protected override Color GetResult(float t0, float t1, float t2, float t3 = 1)
    {
        if (t0 < 0 || t0 > 1) throw new ArgumentException("r");
        if (t1 < 0 || t1 > 1) throw new ArgumentException("g");
        if (t2 < 0 || t2 > 1) throw new ArgumentException("b");
        if (t3 < 0 || t3 > 1) throw new ArgumentException("a");
        return new Color(t0, t1, t2, t3);
    }

    // ...
}

// (0.5 0.5 0.5 1) → new Color(0.5f, 0.5f, 0.5f, 1.0f);
// (1 2 3 4) → invalid (ArgumentException thrown)
```

#### Creating an alias parser

To create a parser for a type that uses the result of the default parser for another type and converts it into a new value, implement `AliasParser<TBase, TAlias>`, specifying the type whose default parser should be used (`TBase`) and the type to which that parser's result will be converted (`TAlias`). For instance, consider the source code for the `ArrayParser`, which converts the result of a parser returning an `IEnumerable<T>` and converts it to a `T[]`:

```csharp
public class ArrayParser<T> : AliasParser<IEnumerable<T>, T[]>
{
    public override T[] Convert(IEnumerable<T> baseValue) => baseValue.ToArray();
    
    // ...
}
```

Notice how the `ArrayParser<T>` converts one parsed value—`IEnumerable<T>`—into another—`T[]`.

#### Creating a covariant parser

`CovariantParser<TBase,TAlias>` is a special kind of `AliasParser<TBase,TAlias>` for cases where `TBase` is a subclass of `TAlias`. For instance, consider the source code for `IListParser`, which produces an `IList<T>` object from a `List<T>` for which a parser already exists. Because a parser for `List<T>` already exists (and because `List<T>` implements `IList<T>`), a parser for an `IList<T>` can be created by using the result of the parser for `List<T>`:

```csharp
public class IListParser<T> : CovariantParser<List<T>, IList<T>> 
{
    public override string GetTypeName() => $"IList<{Parser.GetTypeName<T>()}>";
}
```

#### Implementing a custom parser

You can implement a parser from scratch by extending `ParameterParser<T>` and overriding the abstract `TryParse` method:

```csharp
public abstract bool TryParse (ArgumentInput input, out T result);
```

`TryParse` takes an `ArgumentInput` object which wraps the raw string input from the command line, and returns a `bool` indicating whether or not the parser was able to recover a value from the input. `TryParse` stores the parsed result into the `result` parameter. If `TryParse` returns `false`, the user entered malformed input and the value of `result` is ignored; if `TryParse` returns `true`, parsing succeeded and `result` contains the parsed input of type `T`.

`ArgumentInput` contains methods to help parse the command line input. Parsers parse from left to right and claim characters as they go by calling `ArgumentInput.Claim(int count)`, which removes `count` characters from the beginning of the input. Once a character is claimed, it can no longer be used by any other parser. The number of characters remaining in the input can be found with `ArgumentInput.Length`, and a character at an arbitrary position in the input can be retrieved using `ArgumentInput[int index]`. For example:

```csharp
using Cronyx.Console.Parsing;
using UnityEngine;

ArgumentInput input = new ArgumentInput ("Hello world!");

Debug.Log(input[0]); // Logs 'H'
Debug.Log(input.Length); // Logs '12'

input.Claim(6); // Claims "Hello " from the beginning of the input
Debug.Log(input[0]); // Logs 'w'
Debug.Log(input.Length); // Logs '6'
```
Additionally, all whitespace characters can be trimmed from the beginning of the input using `ArgumentInput.TrimWhitespace`, and `ArgumentInput.Match` can be used to check if a specified token exists at the beginning of the input:

```csharp
ArgumentInput input = new ArgumentInput("     foo    bar");

input.TrimWhitespace(); // Trim whitespace at the beginning of the input

Debug.Log(input[0]); // Logs 'f'
Debug.Log(input.Match("foo")); // Logs 'True'

input.TrimWhitespace(); // Trim whitespace between "foo" and "bar"

Debug.Log(input[0]); // Logs 'b'
Debug.Log(input.Match("foo")); // Logs 'False'
```

There are few things to keep in mind when implementing parsing logic in the `TryParse` method:

<ul>
<li>
<h4>Parsers can invoke other parsers</h4>
<p>Parsers are able to invoke other parsers, allowing for one parser to use the implementation of another or allowing you to create nested parsers. To obtain a reference to another parser, instantiate that parser directly and then use it, e.g.:</p>

```csharp
StringParser parser = new StringParser();

// ...

if (parser.TryParse(input, out string value))
{
    // Use the value
}
```

<p>However, it is often more desirable to get the default parser for a certain type automatically using <code>Parser.GetParser&lt;T&gt;()</code>(especially when the desired type is unknown). It is best to call <code>Parser.GetParser&lt;T&gt;()</code> as late as possible (ideally in the <code>TryParse</code> method itself) to ensure that a parser for that type exists and has been registered by the time a command that uses that parameter type is called.</p>
</li>

<li>
<h4>Special characters</h4>
<p>Your parser should avoid claiming special characters unless you know for certain that these characters are part of your argument. A special character is any kind of grouping symbol or separator, such as parenthesis (<code>()</code>), brackets (<code>[]</code>), braces (<code>{}</code>), colons (<code>:</code>), or commas (<code>,</code>). A set of all special characters can be obtained through <code>Parser.SpecialChars</code> and a character is special if <code>Parser.IsSpecial(char c)</code> returns true.</p> 
<p>Due to the simple nature of the argument parser, parsers should avoid claiming these characters, as they may be part of an enclosing nested type, such as an array or list. For instance, the string parser will only claim special characters when they are surrounded by grouping characters, like shown below:</p>

<ul>
<h4>StringParser</h4>
<li><p><code>foo)</code>&rarr;<code>foo</code></p><i>The parser cannot know whether the final <code>)</code> symbol forms a part of the grouping symbols of an enclosing type, such as an array, list, or tuple, and so it is not claimed.</i></li>
<li><p><code>"foo)"</code>&rarr;<code>foo)</code></p><i>Because the <code>)</code> is surrounded by quotes, the string parser knows it can be claimed, and produces a string containing <code>foo)</code>.</i></li>
</ul>

<p>To signal to other parsers that a character should be considered special, use <code>Parser.AddSpecialChar(char c)</code>, passing the character that should be considered special. A good place to do this is inside the constructor of your <code>ParameterParser&lt;T&gt;</code> class.
</li>

<li>
<h4>Assume that the first character is not whitespace</h4>
<p>Across all the default parsers, it is assumed that by the time the <code>TryParse</code> method is called, <code>input.Length</code> is greater than zero and that <code>input[0]</code> is not a whitespace character. In other words, it is assumed that <code>input</code> (1) contains at least one character and that (2) this character is not a whitespace character. You should check that these conditions are true before performing your parsing. If they are not, return <code>false</code>. Consider the following method stub for the <code>CharParser</code>, which checks that these conditions are true before parsing:</p>
<pre lang="csharp">
public override bool TryParse(ArgumentInput input, out char result)
{
    result = '\0';
    if (input.Length == 0 || char.IsWhiteSpace(input[0])) return false; // Unexpected EOL or whitespace
    // Rest of parsing logic...
}
</pre>
<p>This also entails that when calling the parser of one type from within the parser of another, one should take care to ensure that the inner parser's <code>TryParse</code> is not called when <code>input[0]</code> is a whitespace character. Calling <code>input.TrimWhitespace()</code> can remove all leading whitespace for this purpose.</p>
</li>

<li>
<h4>Allow whitespace flexibility where possible</h4>
<p>Where possible, multiple occurrences of whitespace characters should be treated as if just one whitespace character was entered, and in some cases, whitespace may be entirely disregarded. For instance, all of the following <code>List&lt;int&gt;</code> representations are equivalent, even though they may differ in how many whitespace characters they contain:</p>
<ul>
<li><code>[1,2,3]</code></li>
<li><code>[1,&nbsp;&nbsp;&nbsp;2,&nbsp;&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;]</code></li>
<li><code>[&nbsp;&nbsp;1&nbsp;&nbsp;,&nbsp;&nbsp;2&nbsp;&nbsp;,&nbsp;&nbsp;3&nbsp;&nbsp;]</code></li>
</ul>
</li>
</ul>

For a reference on how you might implement custom parsing logic for your own type, see the source code for the built-in parser types [here](https://github.com/cronyxllc/DeveloperConsole/tree/main/console/Packages/com.cronyx.console/Runtime/Scripts/Parsing/Parsers). The [`StringParser`](https://github.com/cronyxllc/DeveloperConsole/blob/main/console/Packages/com.cronyx.console/Runtime/Scripts/Parsing/Parsers/StringParser.cs) class may serve as a good starting point to get the hang of implementing your own parser.

### Registering and using your parser

Once you have created and implemented your own custom parser using one of the above methods, you must register it with the `Parser` class in order for it be used as the default parser for that type. These registration methods should be called as early as possible—ideally during your project's main initialization code—to prevent a `ParserNotFoundException` from being called.

If you instead want to use your parser situationally, rather than as a default parser for all parameters of its type, you can mark an attribute to be parsed with your parser type using the [`Parser` property of the `PositionalAttribute` and `SwitchAttribute`](https://github.com/cronyxllc/DeveloperConsole/wiki/Parsing-command-line-arguments#setting-a-custom-parameter-parser).

#### The `AddParser` method

A default parser for a (non-generic) parser can be specified by calling the `Parser.AddParser<T>(ParameterParser<T> parser)` generic method with an instance of your parser (for information on specifying a default parser for types with generic type parameters, see [below](#The-BindGenericParser-method)). For instance, say that you have created the following parser for a `MyData` struct:

```csharp
using Cronyx.Console.Parsing;

public struct MyData
{
    // Your data
}

public class MyDataParser : ParameterParser<MyData>
{
    // Parser implementation
}
```

You can register your parser by passing an instance of the `MyDataParser` class to the `AddParser` method, like so:

```csharp
Parser.AddParser(new MyDataParser());
```

and the type that this parser parses (i.e. `MyData`) will be inferred from generic type inference.

#### The `BindGenericParser` method

For a parser containing generic parameters, such as `IEnumerableParser<T>`, it would certainly be exhausting to call `AddParser` for each possible generic type instantiation:

```csharp
using Cronyx.Console.Parsing;

Parser.AddParser(new IEnumerableParser<int>());
Parser.AddParser(new IEnumerableParser<char>());
Parser.AddParser(new IEnumerableParser<float>());
Parser.AddParser(new IEnumerableParser<string>());

// ...
// Exhausting work isn't it?
```

Instead, use `Parser.BindGenericParser`, specifying first the generic type definition of the type to be parsed and secondly the type definition of the parser to parse that type:

```csharp
Parser.BindGenericParser(typeof(IEnumerable<>), typeof(IEnumerableParser<>));
```

In addition to saving yourself the labor of many `AddParser` calls, this approach can created parsers for nested types (such as `IEnumerable<IEnumerable<int>>`) on-the-fly, and will only instantiate generic parsers as they are needed (why create an `IEnumerableParser<string>` or a `IEnumerableParser<int>` when only a `IEnumerableParser<float>` is needed?).

Please keep the following points in mind when calling `BindGenericParser`:
* Both the `genericTypeDefinition` and `parserType` parameters must be generic type definitions, such that [`Type.IsGenericTypeDefinition`](https://docs.microsoft.com/en-us/dotnet/api/system.type.isgenerictypedefinition?view=net-5.0#System_Type_IsGenericTypeDefinition) returns true.
* The number of generic type arguments in the `genericTypeDefinition` parameter must match the number of generic type arguments in `parserType`.
* The type specified by the `parserType` parameter must have a parameterless constructor, which may or may not be publicly accessible.
* The type specified by the `parserType` parameter must be a concrete, non-abstract class. That is, it must be instantiable.