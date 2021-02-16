## Supported Parameter Types

This package supports a rich variety of built-in parameter types that are documented in the tables below. Please refer back to these tables for information about parameter types, their format, and any notes. Examples of valid input for each parameter are marked with a ✔️, and examples of invalid input are marked with an :x:. To add parsers for custom parameter types to the parser, see the section on extending supported parameter types.

<sup>[1]</sup>&nbsp; — Indicates that parenthesis and brackets may be used interchangeably, and that values may be optionally separated by commas. Duplicate and leading/trailing commas are not allowed.

### Basic C# Types

All C# value types and strings are supported by default.

Parameter Type | Format | Examples | Notes (if any)
---------------|--------|----------|----------------
`char` | Any single character | <ul><li>:heavy_check_mark: `a`</li><li>:heavy_check_mark: `b`</li><li>:heavy_check_mark: `1`</li><li>:x: `abc`</li><li>:x: `123`</li></ul> | 
`string` | A quoted or unquoted string | <ul><li>:heavy_check_mark: `foo`</li><li>:heavy_check_mark: `"hello world"`</li><li>:heavy_check_mark: `"foo\" {bar} [baz]"`</li><li>:heavy_check_mark: `""`</li><li>:x: `{foo}`</li><li>:x: `foo[[`</li><li>:x: `foo bar`</li></ul> | Value may or may not be surrounded by single or double quotes. To include whitespace or to type an empty string, value must be quoted. Due to the nature of the left-recursing parser, special characters such as `(`, `)`, `{`, `}`, `[`, or `]` (among others) may not be used in strings unless they are surrounded by quotes. See below for which characters are considered "special"
`sbyte` | Any integer between `-128` and `127` inclusive | <ul><li>:heavy_check_mark: `50`</li><li>:heavy_check_mark: `-22`</li><li>:heavy_check_mark: `127`</li><li>:x: `47.7`</li><li>:x: `1000`</li></ul>
`byte` | Any integer between `0` and `255` inclusive | <ul><li>:heavy_check_mark: `50`</li><li>:heavy_check_mark: `255`</li><li>:x: `-10`</li><li>:x: `47.7`</li><li>:x: `1000`</li></ul>
`short` | Any integer between `-32768` and `32767` inclusive | <ul><li>:heavy_check_mark: `50`</li><li>:heavy_check_mark: `32767`</li><li>:heavy_check_mark: `-1500`</li><li>:x: `47.7`</li><li>:x: `1000000`</li></ul>
`ushort` | Any integer between `0` and `65535` inclusive | <ul><li>:heavy_check_mark: `50`</li><li>:heavy_check_mark: `65535`</li><li>:x: `-10`</li><li>:x: `47.7`</li><li>:x: `100000`</li></ul>
`int` | Any integer between `-2147483648` and `2147483647` inclusive | <ul><li>:heavy_check_mark: `50`</li><li>:heavy_check_mark: `32767`</li><li>:heavy_check_mark: `-1500`</li><li>:x: `47.7`</li><li>:x: `10000000000`</li></ul>
`uint` | Any integer between `0` and `4294967295` inclusive | <ul><li>:heavy_check_mark: `50`</li><li>:heavy_check_mark: `65535`</li><li>:x: `-3`</li><li>:x: `47.7`</li></ul>
`long` | Any integer between `-9223372036854775808` and `9223372036854775807` inclusive | <ul><li>:heavy_check_mark: `281231`</li><li>:heavy_check_mark: `32767`</li><li>:heavy_check_mark: `-15030`</li><li>:x: `47.7`</li></ul>
`ulong` | Any integer between `0` and `18446744073709551615` inclusive | <ul><li>:heavy_check_mark: `50`</li><li>:heavy_check_mark: `65535`</li><li>:x: `-3`</li><li>:x: `47.7`</li></ul>
`float` | A decimal value in the range <code>±1.5 x 10<sup>−45</sup></code> to <code>±3.4 x 10<sup>38</sup></code> | <ul><li>:heavy_check_mark: `10`</li><li>:heavy_check_mark: `-71.1023`</li></ul>
`double` | A decimal value in the range <code>±5.0 × 10<sup>−324</sup></code> to <code>±1.7 × 10<sup>308</sup></code> | <ul><li>:heavy_check_mark: `10`</li><li>:heavy_check_mark: `-71.1023`</li></ul>
`decimal` | A high-precision decimal value in the range <code>±1.0 x 10<sup>-28</sup></code> to <code>±7.9228 x 10<sup>28</sup></code> | <ul><li>:heavy_check_mark: `10`</li><li>:heavy_check_mark: `-71.1023`</li></ul>
`bool` | A boolean value | <ul><li>:heavy_check_mark: `TRUE`</li><li>:heavy_check_mark: `f`</li><li>:heavy_check_mark: `1`</li></ul> | Value can be one of the following (case-insensitive): `{true, false, T, F, 1, 0}`

### Basic Unity types

Parameter Type | Format | Examples | Notes (if any)
---------------|--------|----------|----------------
[`Vector2`](https://docs.unity3d.com/ScriptReference/Vector2.html)[<sup>[1]</sup>](#Supported-Parameter-Types) | `(x:float y:float)` | <ul><li>:heavy_check_mark: `(5, 6)`</li><li>:heavy_check_mark: `[10.5 -4]`</li><li>:heavy_check_mark: `(0, 0)`</li><li>:x: `(a, b)`</li><li>:x: `(1 2 3)`</li></ul> |
[`Vector2Int`](https://docs.unity3d.com/ScriptReference/Vector2Int.html)[<sup>[1]</sup>](#Supported-Parameter-Types) | `(x:int y:int)` | <ul><li>:heavy_check_mark: `(5, 6)`</li><li>:heavy_check_mark: `[10 -4]`</li><li>:heavy_check_mark: `(0, 0)`</li><li>:x: `(4.0, 1.2)`</li><li>:x: `(1 2 3)`</li><li>:x: `(foo, bar)`</li></ul>
[`Vector3`](https://docs.unity3d.com/ScriptReference/Vector3.html)[<sup>[1]</sup>](#Supported-Parameter-Types) | `(x:float y:float z:float=0.0)` | <ul><li>:heavy_check_mark: `(5, 6, 7)`</li><li>:heavy_check_mark: `[10.5 -4]`</li><li>:x: `(a, b)`</li><li>:x: `(1 2 3 4)`</li></ul> | Third argument, `z`, is optional and will be set to zero if unspecified.
[`Vector3Int`](https://docs.unity3d.com/ScriptReference/Vector3Int.html)[<sup>[1]</sup>](#Supported-Parameter-Types) | `(x:int y:int z:int=0)` | <ul><li>:heavy_check_mark: `(5, 6, 7)`</li><li>:heavy_check_mark: `[10 -4]`</li><li>:x: `(a, b)`</li><li>:x: `(1 2 3 4)`</li><li>:x: `(1.3 2.0 4.5)`</li></ul> | Third argument, `z`, is optional and will be set to zero if unspecified.
[`Vector4`](https://docs.unity3d.com/ScriptReference/Vector4.html)[<sup>[1]</sup>](#Supported-Parameter-Types) | `(x:float y:float z:float=0.0 w:float=0.0)` | <ul><li>:heavy_check_mark: `(5, 6, 7, 8)`</li><li>:heavy_check_mark: `[10.5 -4 1.2]`</li><li>:heavy_check_mark: `[10.5 -4]`</li><li>:x: `(a, b, c)`</li><li>:x: `(1 2 3 4 5)`</li><li>:x: `(1)`</li></ul> | Third and fourth arguments (`z`, `w`) are optional and will be set to zero if unspecified. For instance, `(1 2)` is equivalent to `(1 2 0 0)` and `(1 2 3)` is equivalent to `(1 2 3 4)`.