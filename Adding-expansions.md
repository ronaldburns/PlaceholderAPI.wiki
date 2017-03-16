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
	public List<String> getSupportedTokens() { // Empty list will just not show, whereas null means %id%
    	    return Arrays.asList((String) null);
	}

	@Override
	public String getVersion() {
   	    return "1.0";
	}

	@Override
	public Text onPlaceholderRequest(Player player, Optional<String> token) {
	    // parser will take a string and return a text - this will usually be either a TextSerializer or Text#of(...);
            return Text.of("Super Player: " + player.getName());
	}
    }
}
```

There is also an interface you can implement, called `ConfigurableExpansion`, that allows you to load data from the configuration file for PlaceholderAPI. If there is no data in the configuration file for your expansion, default values will be saved into the config file.
```java
//ConfigSerializable annotation is optional but recommended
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
    public Text onPlaceholderRequest(Player player, Optional<String> token) {
	return TextSerializers.FORMATTING_CODE.deserialize(prefix + player.getName() + suffix); // You can use the settings like normal
    }

    public static TypeToken<Example> type = TypeToken.of(Example.class);

    @Override
    public TypeToken<Example> getToken() {
	return type;
    }
}
```