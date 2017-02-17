There are two primary ways to add an expansion to PlaceholderAPI. Because PlaceholderAPI provides a service, `PlaceholderService`, it is fairly simple to add placeholders.
```java
@Plugin(name = "Example", id = "example", version = "1.0", dependencies = { @Dependency(id = "placeholderapi") })
public class Example {

	PlaceholderService s;

	@Listener
	public void onstart(GameStartingServerEvent e) {
        // I use provideUnchecked but it is recommended to use provide instead.
		s = Sponge.getServiceManager().provideUnchecked(PlaceholderService.class);
		// Using the functional registration is not as recommended because it is not as powerful.
		s.registerPlaceholder(this, this::parse); //registers with token "example"
        s.registerPlaceholder(this, new ExamplePlaceholder()); //registers with provided token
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
		public Text onPlaceholderRequest(Player player, Optional<String> token, Function<String, Text> parser) {
			// parser will take a string and return a text - this will usually be either a TextSerializer or Text#of(...);
			return parser.apply("Super Player: " + player.getName());
		}
	}
}
```