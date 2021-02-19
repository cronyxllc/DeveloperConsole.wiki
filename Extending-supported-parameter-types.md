## Extending supported parameter types

### Overview

While the DeveloperConsole supports a wide variety of parameter types as part of its built-in command line parser, you may at some point desire to add support for a custom parameter type. Adding support for a custom parameter type is a simple two-step process:

1. Create a class that implements `ParameterParser<T>` (or one of its subclasses, such as `CompoundParser` or `AliasParser`) which will handle parsing and returning an instance of your custom type.
2. Register an instance of your `ParameterParser<T>` implementation with the `Parser` class by calling `Parser.AddParser<T>(ParameterParser<T> parser)`, or alternatively `Parser.BindGenericParser(Type genericTypeDefinition, Type parserType)` for parsers that return a result that has generic type arguments.

The rest of this article will explain this process in detail.

### Implementing `ParameterParser<T>`

To create a parser for a given type, you implement the abstract `ParameterParser<T>` class or one of its subtypes, such as `CompoundParser` or `AliasParser`. `T` is a type argument which represents the type of the object that your parser will produce. For instance, a parser which parses and returns a `string` might look like this:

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

The `CompoundParser` allows some flexibility in its syntax. By default, `CompoundParser` will use parenthesis and brackets as grouping symbols, and elements may be optionally separated by commas (duplicate or leading and trailing commas are not allowed). These grouping symbols and separators can be customized to use any other character:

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

`CovariantParser<TBase,TAlias>` is a special kind of `AliasParser<TBase,TAlias>` for cases where `TBase` is a subclass of `TAlias`. Use it for when you desire a parser for a parameter of type `TAlias` that implements or extends `TBase`. For instance, consider the source code `IListParser`, which produces an `IList<T>` object from a `List<T>` for which a parser already exists:

