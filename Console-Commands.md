### Overview

Console commands represent subroutines that can be invoked from the console. Every command has two parts: a unique name to distinguish it from other commands, and a function that is invoked to call and process the command. Commands are invoked by entering the name of the command into the console, such as `"help"` or `"pwd"`. Any additional arguments can be passed to the command by entering them after the command name in the format `<command> [args]`. Before a command can be invoked, it must be registered to the console. There are several ways to create and register commands in this package. This page serves to document how to create, register, and use console commands, and some guidelines for doing so.

### Guidelines for naming commands

It is worth remembering that command names are case-insensitive and that leading and trailing whitespace around commands names is ignored. When entering a command to the console, single or double quotes may surround the command name. For example, all of the following command names are equivalent, and will invoke the same command when entered to the console:

* `foo`
* `FOO`
* `'  foo  '`
* `"  FOO  "`

Command names cannot be null, empty, or composed only of whitespace characters. For instance, all of the following strings would be **invalid** names for a command:

* `null`
* `""` (empty string)
* `"  "` (whitespace only)
* `"\n\t\r"` (whitespace only)

While leading and trailing whitespace around a command name is ignored, whitespace *within* a command name is not. While you are allowed to include whitespace within a command name, it is not recommended to do so, as this can make the command difficult to invoke, and can cause confusion among other commands. For instance, while it would be valid to name two different commands `create` and `create cube`, this would lead to several confusing scenarios:

* `$ create` &rarr; invokes `create` command
* `$ create cube` &rarr; invokes `create` command, passing `cube` as an argument
* `$ "create cube"` &rarr; invokes `create cube` command

As you can see, it is easy to confuse the `create` command with `create cube`, and so this practice should be avoided. Furthermore, in order to invoke a command that has whitespace embedded in its name, the command name must always be surrounded by quotes. This makes calling the command quite cumbersome in practice. Additionally, while quotes (`"` and `'`) may technically be used in command names, these must be escaped when entered to the console using a backslash character (`\"` or `\'`) and should be avoided as such.

For these reasons, the following guidelines are advised when naming your own commands:

* :heavy_check_mark: **DO** use short, one-word command names, such as `help` and `list` that succinctly describe the operation that they perform.
* :heavy_check_mark: **DO** use dashes or underscores to separate words in command names, such as in `create-cube` or`draw-ray`, where it is otherwise impossible to use a single word, or when using one word would be less descriptive than using multiple words.
* :x: **DO NOT** use spaces in command names, as this can be a potential source of confusion and makes invoking the command difficult.
* :x: **DO NOT** use special characters (such as `λ`, `§`, `"`, etc.) or escape characters (such as `\n` or `\b`) as it may be difficult or impossible to type these on a keyboard.
* :x: **DO NOT** use command names that are already in use, such as the names of built-in commands like `help` or `list`. This will either cause exceptions at runtime or will result in your command being "hidden."
