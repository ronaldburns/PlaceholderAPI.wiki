There are two primary ways to add an expansion to PlaceholderAPI. Because PlaceholderAPI provides a service, `PlaceholderService`, it is fairly simple to add placeholders.
```Java
@Plugin(name = "Example", id = "example", version = "1.0", dependencies = { @Dependency(id = "placeholderapi") })
public class Example {

    PlaceholderService s; // Make sure you add PlaceholderAPI to your gradle/maven dependencies

    @Listener
    public void onStart(GameStartingServerEvent e) {
        // I use provideUnchecked but it is recommended to use provide instead, unless you can guarantee the existence of the service
	s = Sponge.getServiceManager().provideUnchecked(PlaceholderService.class);
	// Using the functional registration is not as recommended because it is not as powerful.
        // Register returns a boolean indicating whether the registration was successful.
	s.registerPlaceholder(this, this::parse); //registers with token "example"
        s.registerPlaceholder(new ExampleExpansion()); //registers with provided token
    }

    public Text parse(Player player, Optional<String> token) {
	return Text.of("Player: " + player.getName());
    }
    
    public static class ExampleExpansion implements Expansion {

	@Override
	public boolean canRegister() {
	    return true;
	}

	@Override
	public String getAuthor() {
	    return "Wundero";
	}

	@Override
	public String getIdentifier() { // Avoid using '_' in your ID's
	    return "superexample";
	}
 
	@Override
	public List<String> getSupportedTokens() { // Null string will display %placeholder%
    	    return Arrays.asList((String) null); // This list can be null or empty if you have no tokens
	}

	@Override
	public String getVersion() {
   	    return "1.0";
	}

	@Override
	public Object onValueRequest(Player player, Optional<String> token) {
            // Strings returned here, when placed into texts, will be parsed for &x colour codes
            return "Super Player: " + player.getName();
	}
    }
}
```
### Extra interfaces
There are several extra interfaces implementable that allow you to use extended capabilities in PlaceholderAPI.

#### `ConfigurableExpansion`
One of these interfaces is called `ConfigurableExpansion`, and it allows you to load data from the configuration file for PlaceholderAPI. If there is no data in the configuration file for your expansion, default values will be saved into the config file.
```java
//ConfigSerializable annotation is optional but recommended
@ConfigSerializable
public class Example implements ConfigurableExpansion {

    @Setting
    public boolean enabled = false; // Settings are populated like a normal config class
    @Setting
    public String prefix = "Hello ";
    @Setting
    public String suffix = "!";

    @Override
    public boolean canRegister() { // This is called after the settings are populated
	return enabled;
    }

    @Override
    public String getIdentifier() { // The identifier the expansion registers is NOT configurable
	return "example";
    }

    @Override
    public String getAuthor() {
	return "Wundero";
    }

    @Override
    public String getVersion() {
  	return "1.0";
    }

    @Override
    public List<String> getSupportedTokens() { // "" and null are functionally equivalent in showing %id%
	return Arrays.asList("");
    }

    @Override
    public Object onValueRequest(Player player, Optional<String> token) {
	return prefix + player.getName() + suffix; // You can use the settings like normal
    }

    public static TypeToken<Example> type = TypeToken.of(Example.class);

    @Override
    public TypeToken<Example> getToken() {
	return type;
    }
}
```
#### `ListeningExpansion`
`ListeningExpansion` is an interface that will register listening methods when registered. This allows simple plugins to let PlaceholderAPI handle listener registration, standalone placeholders to work with listeners, and provides a convenience for plugins. This interface asks for only one extra method to be implemented, and it looks like this:
```java
@Override
public Optional<Object> getPlugin() {
    // Here you can decide whether to return your plugin or nothing.
    // If the optional is empty, PlaceholderAPI will use itself as the plugin.
    // If the object returned is not a proper plugin, an IllegalArgumentException will be thrown when registered.
    ...
}
```
#### `ReloadableExpansion`
This interface allows developers to be notified of when their placeholder is being reloaded by PlaceholderAPI. Reloads can happen when a player is refreshing the placeholder or if an internal function decides it should be reloaded. This interface is really only useful if you plan to have data that doesn't get automatically updated by the game and is NOT in a configuration file (use `ConfigurableExpansion` for that, it will automatically reload data from file for you), such as Database caches or other files. It, like the other interfaces, only specifies one additional method to `Expansion`, and that is:
```java
@Override
public boolean reload() {
    // Do whatever you want. The returned boolean should be whether your reload was successful.
    // Note that if this method returns false, the placeholder will not be re-registered into PlaceholderAPI and will no longer work, even if PlaceholderAPI is reloaded again.
    ...
}
```