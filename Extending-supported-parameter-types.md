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

Parameter parsers can be implemented in varying degrees of complexity, depending on your use case. For simple parsers which combine a series of objects into a result type, extend `CompoundParser<T0, T1, ..., TResult>`. For parsers which convert the result of another parser into a new result type, extend `AliasParser<TBase, TAlias>`. If neither of these options meet your needs, you can implement your own parameter parser with a custom syntax by extending `ParameterParser<T>` and implementing the `TryParse` method.

#### Creating a compound parser

`CompoundParser` offers the simplest and most convenient method to parse a compound type. For instance, consider the following example which shows how to create a parser for a custom `MyData` struct:




