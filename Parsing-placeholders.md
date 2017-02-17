In the `PlaceholderService` class, there are many ways to parse placeholders, however it boils down to only a few main differences.

```java
1: Text replacePlaceholders(Player player, String text);

2: Text replacePlaceholders(Player player, TextTemplate text);

3: String replacePlaceholdersLegacy(Player player, String text);
```
### Replace placeholders in a String
This is the first major way to parse for placeholders. The service will consume the inputted String, convert it into a text template (by default it will parse %...% into the template, but open/close args can be specified), and then it will fill the arguments that it can.

#### Optional arguments:
- Open/Close args - if you don't want to use %...%, you can specify a character or several characters (if more than one character is specified, they are not parsed in order, but instead used as substitutions. For example, "%{" supports {... and %..., but not %{...) to use as surrounding characters for the placeholders to parse
- TextSerializer - some placeholders will return strings like "&aHi", depending on the implementation; this will allow you to use a text serializer to parse those, rather than using Text.of().

### Replace placeholders in a TextTemplate
This is the second way to replace placeholders. This will populate the TextTemplate arguments and then apply them. Because TextTemplate already supports open/close args, you must specify them in the provided template.

#### Optional arguments:
- TextSerializer - some placeholders will return strings like "&aHi", depending on the implementation; this will allow you to use a text serializer to parse those, rather than using Text.of().

### Legacy placeholder replacing
This is the third and least powerful method to replace placeholders. Because it returns a string, there is no support for text actions. 

#### Optional arguments:
- Open/Close args - if you don't want to use %...%, you can specify a character or several characters (if more than one character is specified, they are not parsed in order, but instead used as substitutions. For example, "%{" supports {... and %..., but not %{...) to use as surrounding characters for the placeholders to parse.
- TextSerializer - this will convert any text objects into the proper format, such as `&aHi`.