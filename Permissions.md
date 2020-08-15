Here is our latest permission class listing all permissions. To use them, simple replace {plugin_name} with corearena:

Example: Change `{plugin_name}.command.join` to `corearena.command.join`

````java
public class Permissions {

	public static final class Commands {

		// Join arenas
		public static final String JOIN = "{plugin_name}.command.join";

		// Leave arena
		public static final String LEAVE = "{plugin_name}.command.leave";

		// List available arenas
		public static final String LIST = "{plugin_name}.command.list";

		// Rewards' menu.
		public static final String REWARDS = "{plugin_name}.command.rewards";

		// Class' menu.
		public static final String CLASS = "{plugin_name}.command.class";

		/**     ADMIN COMMANDS BELOW    */

		// Toggle an arena's edit mode
		public static final String EDIT = "{plugin_name}.command.edit";

		// Items' menu
		public static final String ITEMS = "{plugin_name}.command.items";

		// Tools' menu
		public static final String TOOLS = "{plugin_name}.command.tools";

		// Open admin menu
		public static final String MENU = "{plugin_name}.command.menu";

		// Manage player nuggets
		public static final String NUGGET = "{plugin_name}.command.nugget";

		// Break the plugin
		public static final String RELOAD = "{plugin_name}.command.reload";

		// Start pending arenas
		public static final String START = "{plugin_name}.command.start";

		// Stop running arenas
		public static final String STOP = "{plugin_name}.command.stop";

		// Create new arenas
		public static final String NEW = "{plugin_name}.command.new";

		// Find arenas at player's location
		public static final String FIND = "{plugin_name}.command.find";

		// Reply to server's conversation
		public static final String CONVERSATION = "{plugin_name}.command.conversation";

		// Teleport to an arena.
		public static final String TP = "{plugin_name}.command.tp";
	}

	public static final class Chat {

		// Being a message with '!' to send it to everyone on the server instead of only players in your arena.
		public static final String GLOBAL = "{plugin_name}.chat.global";

		// Permission to have a red name in the arena chat.
		@Deprecated // Not customizable
		public static final String RED_COLOR = "{plugin_name}.chat.color.red";
	}

	public static final class Bypass {

		// Allow running commands while playing in an arena
		public static final String ARENA_COMMANDS = "{plugin_name}.bypass.arenacommands";
	}

	public static final class Tools {

		// Grants permission to right click with tools as specified in the tools menu and use them.
		public static final String TOOLS = "{plugin_name}.tools";
	}
}
````