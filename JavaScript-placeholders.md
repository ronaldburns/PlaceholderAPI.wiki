### How to add JavaScript placeholders:
To add a script to the plugin, navigate to the `config/placeholderapi/javascript` folder, then add your scripts there. Scripts will be loaded so long as the file ends with the .js file extension. 
### How to make a JavaScript placeholder:
PlaceholderAPI will parse JavaScript using the **[Nashorn](https://en.wikipedia.org/wiki/Nashorn_(JavaScript_engine))** JavaScript engine. Because the plugin loads off of Sponge, all SpongeAPI classes are available for use: for example, you can create a simple function such as this:
```javascript
var main = function() {
    var pName = player.getName(); //Java type player works
    var out = "Hello, "+pName;
    return parser.apply(out);
}

main();
```
This will return "Hello, \<name\>" when called.

#### Available objects provided to the script:
    player - the Player object that the placeholder is parsing for
    server - the Server the plugin is running on
    parser - a function that takes in a String and returns a Text object (similar to converting &aHi to a green Hi)
    args - a string array that holds all tokens provided to the variable.

Example using all provided objects:
```javascript
var main = function() {
    var pName = player.getName(); //Java type player works
    var out = "Hello, "+pName+"!";
    var online = server.getOnlinePlayers().size();
    out = out + " There are " + online+" players online!";
    out = out + (args!=null && args.length>0?" "+args[0]:"");
    return parser.apply(out);
}

main();
```
When provided %javascript_\<script\>_Hi!%, the output is "Hello, \<name\>! There are \<online\> players online! Hi!"

## TODO more info on JS in java w/ Nashorn (for Text specifically)