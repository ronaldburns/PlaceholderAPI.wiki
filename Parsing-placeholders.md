In the `PlaceholderService` class, there are many ways to parse placeholders, however it boils down to only a few main differences.

```java
1: Text replacePlaceholders(Player player, String text);

2: Text replacePlaceholders(Player player, TextTemplate text);

3: String replacePlaceholdersLegacy(Player player, String text);

4: Map<String, Object> fillPlaceholders(Player player, TextTemplate template);
```
### Replace placeholders in a String
This is the first major way to parse for placeholders. The service will consume the inputted String, convert it into a text template (by default it will parse `%...%` into the template, but open/close args can be specified), and then it will fill the arguments that it can.

#### Optional arguments:
- Open/Close args - if you don't want to use `%...%`, you can specify a character or several characters (if more than one character is specified, they are parsed as literal string parameters. For example, `%{` and `}%` will match against `%{...}%` only) to use as surrounding characters for the placeholders to parse.
- Pattern - If you want to use your own regular expression pattern for matching variables, you can compile a pattern and provide it. I recommend providing a case-insensitive pattern that looks something like this: `[x]([^ xy]+)[y]` (Matches `x...y`). The space is useful to prevent compatibility issues, but not really necessary for use cases where other placeholder systems will not be parsing the string.

### Replace placeholders in a `TextTemplate`
This is the second way to replace placeholders. This will populate the `TextTemplate` arguments and then apply them. Because `TextTemplate` already supports open/close args, you must specify them in the provided template. For the same reason, regular expression parsing is not needed due to the nature of `TextTemplate`s.
#### Optional arguments:
- Arguments - This allows you to provide your own arguments to the `TextTemplate`. PlaceholderAPI will use the provided arguments over its own arguments when building the template into a `Text`.

### Legacy placeholder replacing
This is the third and least powerful method to replace placeholders. Because it returns a string, there is no support for text actions. 

#### Optional arguments:
- Open/Close args - if you don't want to use `%...%`, you can specify a character or several characters (if more than one character is specified, they are parsed as literal string parameters. For example, `%{` and `}%` will match against `%{...}%` only) to use as surrounding characters for the placeholders to parse.
- Pattern - If you want to use your own regular expression pattern for matching variables, you can compile a pattern and provide it. I recommend providing a case-insensitive pattern that looks something like this: `[x]([^ xy]+)[y]` (Matches `x...y`). The space is useful to prevent compatibility issues, but not really necessary for use cases where other placeholder systems will not be parsing the string.

### Filling placeholders
This is the fourth way to replace placeholders. If you want your plugin to have final say in what goes into the `TextTemplate` rather than letting PlaceholderAPI handle it, you can have PlaceholderAPI return what it would fill the template with instead. This allows you to modify what PlaceholderAPI would put into the template as well, in case you need to.