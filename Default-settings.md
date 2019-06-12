Find the default main settings and arena settings below:

# Main settings file

For your convenience, here are the default main configuration settings from the settings.yml file:

````yaml
# !-----------------------------------------------------------------------------------------!
#                     Welcome to ${project.name}'s main configuration
#
#   This settings file holds all the major options that apply overall in your gameplay.
#
#   1) If you'd like to customize individual arena/class/upgrade/.. edit their appropriate
#      file.
#
#   2) If you'd like to edit messages like 'Arena starts in ...', create a new folder
#      named "localization" within ${project.name} folder and restart your server.
#      Your localization will be copied there and be ready to be customized.
#
# !-----------------------------------------------------------------------------------------!
 
# -------------------------------------------------------------------------------------------
# Configure the global options for every arena.
# -------------------------------------------------------------------------------------------
Arena:
  #
  # Save player's inventory and give it back when they finish playing? If false, players will 
  # be required to have empty inventory before joining.
  #
  Store_Inventories: true
  #
  # If the arena allows players to join with their own equipment (has "Allow_Own_Equipment" to true),
  # should the equipment remain in players' inventory when they die? Otherwise it'll be dropped.
  #
  Keep_Own_Equipment_On_Death: true
  #
  # If the player is found in any arena upon joining, teleport him to spawn (or to his previous location)?
  #
  Move_Forgotten_Players: true
  #
  # If true, items such as swords or bows won't be destroyed and their durability will be
  # unlimited while used in the arena.
  #
  Auto_Repair_Items: false
  #
  # Show the arena phase in the boss bar?
  #
  Display_Phase_Bar: true
  #
  # Show the mob's health in the action bar?
  #
  Display_Mob_Health_Bar: true
  #
  # Do not show death messages in chat when the player dies in the arena?
  #
  Hide_Death_Messages: true
  #
  # If true, the commands in "Commands.x.Console" in each arena .yml file will run for each player
  # separately (with console privilegies). If false, they are only run once from the console.
  #
  # Set to true to enable player-related placeholders in that command list.
  # Even if this is false, you can still use "Commands.x.Player" for each player.
  #
  Console_Commands_For_Each: false
  #
  # Spawn monsters only if at least one player is nearby in the radius around a monster spawner below:
  #
  Spawner_Activation_Radius: 40
  # 
  # Which commands can players run while playing in the arena?
  #
  Allowed_Commands: 
    - /${plugin.command.label}
    - /ma
    - /tell
    - /msg
    - /r
    - /ping
    - /tps
    - /lag
    - /warn
    - /kick
    - /tempban
    - /tempmute
    - /chc ach # In case you have ChatControl, allow admin chat
    - /chc g # In case you have ChatControl, allow global chat
  #
  #
  # Should ${project.name} put all players into a special chat room when they play?
  #
  Chat:
    #
    # Enable per-arena chat here.
    #
    Enabled: true
    #
    # Should we only allow other players within the same arena too see the message?
    # If false, and you still want to send a message to all players, prepend it with an "!".
    #
    Ranged: true
    #
    # Specify the arena chat outlook here. 
    # Variables: {arena} - arena, {player} - the player, {operatorColor} - red color when OP, {message} - the message
    #            Or use PlaceholderAPI for more variables.
    #
    Format: "&3{player} &8> {operatorColor}{message}"
    #
    # Specify the global arena chat outlook here (see Global_Chat). For variables, see the comment above.
    #
    Global_Format: "&8[&3{arena}&8] {operatorColor}{player}: &f{message}"
  #
  # Support for other plugins.
  #
  Integration:
    #
    # Disallow players leveling up or getting mcMMO's exps while playing in an arena?
    #
    Block_McMMO_Experience: true
    #
    # Prevent players leveling up in the Jobs plugin?
    #
    Block_Jobs_Level_Up: true

# -------------------------------------------------------------------------------------------
# Experience is the key essential to the arena experience. While playing in an arena, 
# players receive experience points for killing monsters and lasting longer alive.
#
# After the arena is finished, gained experience levels are converted to Nuggets,
# that players may spend on rewards or class upgrades.
# -------------------------------------------------------------------------------------------
Experience: 
  #
  # How much experience does one level consists of?
  # The level here is the level that player obtains while playing in the arena.
  # The experience is the bar above hotbar in your Minecraft just as normal XP.
  #
  Exp_Per_Level: 30
  #
  #
  # How much is 1 Level obtained in arena worth in Nuggets? (Will be rounded.)
  # By default it's 0.5, which means that 20 Levels = 10 Nuggets.
  #
  Level_To_Nugget_Conversion_Ratio: 0.5
  #
  # Give Nuggets to player who left by disconnecting, click a sign or a command?
  #
  Reward_On_Escape: true
  #
  # When a monster or player is killed, an experience item is dropped next to them.
  #
  # Customize the item here. Use the format: <NAME>:<DATA>
  # Set to 'none' to disable dropping items.
  #
  Item: INK_SACK:12
  Item_Label: "&b{amount} exp"
  #
  # The Gold is a special item allowing you to convert from Nuggets directly
  # into your economy money plugin such as iConomy. Vault required.
  # Get it via /${plugin.command.label} items
  #
  Gold: 
    #
    # How much is 1 piece of Gold worth in your economy plugin?
    #
    Conversion_Ratio: 100
    #
    # In case Vault returns an empty currency, you can specify its name here.
    #
    Currency_Backup_Name: "$"
  #
  # How much and when should players receive experience? (This is only experience, but it will
  # be split into levels if it exceeds Exp_Per_Level (see above))
  #
  Amount: 
    #
    # A mathematical expression calculating the amount of experience given on each next phase.
    # Default: give 5 + 5 exp multiplied by the phase (10 points on the second phase, ..)
    #
    Next_Phase: "5 + (5 * {phase})"
    #
    # Experience for killing.
    #
    Kill: 
      #
      # The experience applied for all mobs if not specified below.
      #
      Global: "10 + (5 * {phase})"
      #
      # Experience for killing players
      #
      Player: "30 + (6 * {phase})"
      #
      # If you use Boss or MythicMobs, you can specify rewards for bosses you created there.
      #
      #"Elite Skeleton": "100 + 10 * {phase}"
      #
      # You may specify custom experience for different mobs. For mob names, see
      # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html
      # *USE CASE SENSITIVE NAMES!*
      #
      CREEPER: "15 + (5 * {phase})"
      #ZOMBIE: "12 + 5 * {phase}"
      #GHAST: "40 + 5 * {phase}"

# -------------------------------------------------------------------------------------------
# Configure the options for player rewards for Nuggets.
# -------------------------------------------------------------------------------------------
Rewards:
  #
  # If true, player can upgrade for example from Tier 1 to Tier 4 directly, instead of
  # having to upgrade to Tier 2 and Tier 3 beforehand.
  #
  Allow_Skipping_Tier: false
  #
  # Should the rewards menu display buttons to obtain blocks, items or packs?
  # If false, the rewards menu jumps directly to class upgrade menu.
  #
  Enable_Material_Rewards: true
  #
  # Change the materials for the tabs in the rewards menu here.
  #
  # If you want to change the labels "Items" etc. to something else, use localization file.
  #
  Menu_Items: 
    Items: EMERALD
    Blocks: OAK_LOG
    Packs: WITHER_SKELETON_SKULL

# -------------------------------------------------------------------------------------------
# Each arena can be dynamically damaged by parts, and then restored back to normal once
# the game finishes. To achieve this, you need to set up two snapshots of the arena:
# an initial and the last, damaged snapshot). Configure the damage here:
# -------------------------------------------------------------------------------------------
Procedural_Damage:
  #
  # Enable realistic block damage with gravitational force?
  #
  Enabled: true
  #
  # Configure behaviour of the custom explosions created in the arena
  #
  Explosions:
    #
    # What is the radius in the circle we scan around the block that was exploded, to make
    # the neighbor blocks fall? Careful, high values (>10) may freeze the server!
    #
    Gravitation_Range: 1
    #
    # The power of various explosion.
    # 
    Power: 
      #
      # By default, Creeper's explosion has the power of 3.0.
      #
      Creeper: 2.8
      #
      # By default, TnT's explosion power is 4.0.
      #
      TnT: 3.0
    #
    # Change how the exploded block hurts nearby entities. This is an extra damage alongside with default
    # explosion damage, but for each block separately.
    #
    Damage:
      #
      # How many blocks around the EXPLODED BLOCK (not the explosion center) we should search for mobs
      # and players?
      #
      Radius: 2
      #
      # The extra damage given to mobs and players nearby (may kill them).
      #
      Damage: 2.2

# -------------------------------------------------------------------------------------------
# Configure different special items found in an arena.
# -------------------------------------------------------------------------------------------
Items:
  #
  # Configure the Bow that shoots Explosive Arrows. Get it via "/ma items".
  #
  Explosive_Bow:
    #
    # The power of the explosion created when an arrow lands. See Procedural_Damage.Explosions.
    #
    Damage: 2.1
    #
    # Should we damage (and potentially kill) players nearby?
    #
    Hurt_Players: true

# -------------------------------------------------------------------------------------------
# Configure the behaviour of the arena setup process.
# -------------------------------------------------------------------------------------------
Setup:
  #
  # Allow monster eggs from (mostly) third party plugins (e.g. a custom boss plugin),
  # otherwise you may get the error "Unrecognized spawner egg data".
  #
  Accept_Unsafe_Monster_Eggs: false

# -------------------------------------------------------------------------------------------
# Here you can configure the clickable signs you may create within this plugin.
# WARNING: Signs only support up to four (4) lines at maximum!
# -------------------------------------------------------------------------------------------
Signs: 
  #
  # Allow creating the [classes] sign (write it on the top) that opens Class Selection Menu?
  #
  Allow_Classes_Sign: true
  #
  # These settings allow you to change the name of the sign in brackets, [].
  # Place the label in [] on the first line.
  #
  Label:
    Class: "class"
    Classes: "classes"
    Team: "team"
    Teams: "teams"
    Upgrade: "upgrade"
    Power: "power"
    Leave: "leave"
    Rewards: "rewards"
  #
  # The sign that will automatically join player if the arena is not yet running.
  #
  Join_Sign_Format: |-
      [&l{arena}&r]
      {state}
      &8{players}/{maxPlayers}
  #
  # The sign that will automatically leave player if they play in the arena.
  #
  Leave_Sign_Format: |-
      [&lLeave&r]
      Click to leave
      {arena}
  #
  # The sign that will automatically give a class to the player (while waiting in lobby).
  #
  Class_Sign_Format: |-
      [&lClass&r]
      {class}
  #
  # The sign that creates an upgrade shop within the arena (usable while players are playing).
  #
  Upgrades_Sign_Format: |-
      [&4Upgrade&r]
      {upgrade}
      {price}
      &7Click to buy.

# -------------------------------------------------------------------------------------------
# We rely on WorldEdit for restoring arena snapshots. The bigger your arena is, the longer
# it takes to restore a snapshot. Configure the settings according to your server hardware.
# -------------------------------------------------------------------------------------------
WorldEdit: 
  #
  # How long can it take, at maximum, to restore an arena snapshot? This is to prevent 
  # server freeze, in case of too large arena, misconfiguration or a possible bug.
  # -------------------------------------------------------------------------------------------
  Execution_Limit: 10 seconds 
  #
  # If you are getting severe memory leaks, set it to true.
  # If you are getting java.io.IOException: Stream Closed, to set this to false to solve this.
  #
  Close_Stream: false

# -------------------------------------------------------------------------------------------
# Toggle the Bungeecords integration that controls various parts inside this plugin.
# -------------------------------------------------------------------------------------------
Bungeecords: 
  #
  # Enable integration across the plugin
  #
  Enabled: true

# -------------------------------------------------------------------------------------------
# An external database allows you to share the same data over multiple servers.
# -------------------------------------------------------------------------------------------
MySQL:
  Enabled: false
  
  # Save each time Nuggets for a player change? Disabled for better performance.
  Aggresive: false
  
  # If your MySQL database is out of sync between your bungee servers,
  # set Debug to [mysql] and look for "Updating MySQL data for x took y ms"
  # Adjust this key to the amount of milliseconds + around 300 ms (6 ticks) for reserve (1 tick = 50 ms).
  # Example: If MySQL takes 83 ms to synchronize, that is under 2 ticks + 6 ticks for reserve is 8.
  Delay_Ticks: 10

  Host: 'localhost'  
  Database: 'minecraft'
  Port: '3306'  
  User: ''  
  Password: ''
  
  Table: '${project.name}'
  
  # For very advanced users, you may customize the connector syntax to MySQL here.
  Connector_Advanced: "jdbc:mysql://{host}:{port}/{database}?autoReconnect=true"

# -------------------------------------------------------------------------------------------
# Aliases are alternative command names which trigger the same command as the main command.
# Separate them with a comma, e.g: aliases: [arena, match]
# * THE FIRST ALIAS IS THE MAIN LABEL, THAT MEANS AT LEAST ONE ALIAS MUST BE SPECIFIED. *
# -------------------------------------------------------------------------------------------
Command_Aliases: [arena, ma, mobarena, corearena]

# -------------------------------------------------------------------------------------------
# Almost each message begins with a prefix, customize it here or set to "" to disable.
# -------------------------------------------------------------------------------------------
Prefix: "&5Arena //&7"

# -------------------------------------------------------------------------------------------
# Change the language of the messages in this plugin, or completelly customize them.
# Currently: en (English), cn (Chinese), ru (Russian), es (Spanish) and it (Italian)
# -------------------------------------------------------------------------------------------
Locale: en

# -------------------------------------------------------------------------------------------
# Time of some plugin's operations is measured. Print a message to the console if they take 
# over the specified amount of time in milliseconds. Set 0 to disable.
# -------------------------------------------------------------------------------------------
Log_Lag_Over_Milis: 100

# -------------------------------------------------------------------------------------------
# Check and notify for newer versions of ${project.name}?
# -------------------------------------------------------------------------------------------
Notify_Updates: true

# -------------------------------------------------------------------------------------------
# Support the developer of this plugin to allow occasional promotional messages ?
# I promise to keep it low key and only display it once a day at maximum.
# -------------------------------------------------------------------------------------------
Notify_Promotions: true

# -------------------------------------------------------------------------------------------
# Debugging allows you to understand the plugin. It will print more messages to the console.
# Specify sections to debug, or ["*"] to print all out, including some special messages.
# Available: ["mysql", "setup"]
# -------------------------------------------------------------------------------------------
Debug: []

# Internal version check, please do not change!
Serialization: ""

# Do not change
Version: 4
````

# Arena settings file

And here is the default arena settings file created individually for each of your arenas:

````yaml
# !-----------------------------------------------------------------------------------------!
#                        Welcome to the individual arena settings file.
# !-----------------------------------------------------------------------------------------!

#
# How many times can player be killed before he gets kicked out of the arena?
# He will still receive the experience he got while playing.
#
Lifes: 3

#
# The minimum class tier that the player must have to play in this arena.
#
Required_Class_Tier: 1

#
# Allow players to join using their own equipment?
#
# This disables "Required_Class_Tier" and will deny players selecting classes.
#
Allow_Own_Equipment: false

#
# Allow mobs to drop their natural drops such as equipment or bones for Skeletons?
#
Natural_Drops: false

#
# Should we randomize where players appear after their death? If false, players
# will be spawned at the same spawnpoint as when the arena started.
#
Random_Respawn_Location: false

#
# Configure player limits
#
Player_Limit: 
  #
  # The minimum amount of players required for this arena to start.
  #
  Minimum: 2
  #
  # The maximum amount of players that may play together.
  #
  Maximum: 8

#
# To prevent lag, limit the total amounts of mob within the arena region.
#
Mob_Limit: 100

#
# Radius around the mob spawner to spawn the mobs, so they aren't stacked up at once place.
#
Mob_Spread: 3

#
# Set to true to allow monsters to burn in sunlight like in vanilla gameplay.
#
# NB: Also controls if monsters can be set on fire by Fire Aspect enchant.
#
Mob_Burn_On_Sunlight: false

#
# You can override the Experience.Amount section from settings here to make your arena give more/less exp.
#
# Disabled by default. uncomment to make it working. See settings.yml for documentation.
#
#Experience: 
#  Next_Phase: "5 + (5 * {phase})"
#  Kill: 
#    Global: "10 + (5 * {phase})"
#    Player: "30 + (6 * {phase})"
#    CREEPER: "15 + (5 * {phase})"

#
# Configure durations of arena parts (count-dows)
#
Duration: 
  #
  # How long to wait before launching the arena, after the first 
  # player joined the lobby? By default it's 30 seconds.
  #
  Lobby: 30 seconds
  #
  # How long should one game last at maximum ? By default it's 5 minutes. 
  # The game may end sooner if there will be a winner.
  #
  Arena: 5 minutes
  #
  # How long should a phase vary?
  #
  Phase: 30 seconds

#
# Configure player interaction with the arena.
#
# For material names (for blocks), please see
# https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
#
Interaction:
  #
  # Should placing a TNT automatically ignite it? If false, TNTs cannot be placed unless in Allow_Placement list below.
  # 
  Ignite_Tnts: true
  #
  # Should right clicking with bones automaticall spawn wolves?
  #
  Spawn_Wolves: true
  #
  # Should right clicking with fireballs ignite them? 
  #
  Launch_Fireballs: true
  #
  # List of blocks you wish the players may break.
  #
  Allow_Breaking: 
    - VINE
    # In 1.13+, you need to specify all leave types manually like ACACIA_LEAVES, see https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html (search with CTRL+F)
    - LEAVES
    - LEAVES_2
  #
  # List of blocks you wish the players may place.
  #
  Allow_Placement: 
    - STONE_BUTTON
    - WOOD_BUTTON # In 1.13+, the name is WOODEN_BUTTON
  #
  # If Arena.Auto_Repair_Items is true in settings.yml, here you can specify items that will still take damage
  #
  Disallow_Auto_Repair:
    - GOLD_SWORD # In 1.13+, the name is GOLDEN_SWORD
  #
  # Apply the effect directly when right clicking item?
  #
  # >> IN DEVELOPMENT, NOT YET WORKING <<
  #Instant_Effect:
  #  - MUSHROOM_SOUP - 2
 
#
# A phase is a single monster wave. Configure its settings here.
#
# Settings with number are activated when the arena enters a certain phase.
# Set to -1 to disable.
#
Phase:
  #
  # This is the final phase. Arena ends when other conditions are met or the time is up.
  #
  Max_Phase: -1
  #
  # From which phase can players kill each other?
  #
  PvP: -1
  #
  # The initial snapshot also captures what's in your chests when the arena starts.
  # You can set it up so the chests are refilled at certain phases, or each x-th phase.
  #
  # Usage:
  # a) Refill only on certain phases: 
  #    Chest_Refill: [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
  # 
  # b) Refill each x-th phase. Here, chests are refilled each 5. phase.
  #    Chest_Refill: 5
  #
  Chest_Refill: -1
  #
  # Automatically stop the arena when there is equals or less then the specified players.
  # MAKE SURE you set the players amount here to be higher or at least equals as the minimum players in arena!
  #
  Players_End: -1
  #
  # You can specify the final phase (the last wave) after which the arena ends, here.
  #
  Arena_End: -1
  #
  # After this phase the arena will end immediatelly when all monsters are killed.
  #
  Arena_End_No_Monsters: -1

#
# When we should enter the next phase?
# Available: 
# a) timer - next phase entered when the phase timer ends (see Duration.Phase)
# b) monsters - next phase entered when all monsters are killed
#
Next_Phase_Mode: timer

#
# The warm-up period between switching phases
#
Next_Phase_Wait: 10 seconds

#
# Commands that are run automatically.
# The 'Player' section contains commands run separately as each player (with their permissions),
# and the 'Console' section contains commands run at once from the console.
#
# Useful information for sending commands as the player:
# > Use "@tell <message>" to send messages to the player. Example:
#   Player:
#     - "@tell Hello there, {player}, thank you for playing in {arena}!"
#
# > There is a special command "@connect <server>" that will send player to another server,
#   if you have a BungeeCords network. Replace <server> with the target server.
#
Commands:
  #
  # Commands run when the arena starts.
  #
  Start: 
    Player: []
    Console: []
  #
  # Command run when the first player has joined the lobby and started arena countdown
  #
  Lobby_Start:
    Player: []
    Console: []
  #
  # Commands run when arena enters a new phase, {phase} (returns a number).
  #
  Phase: 
    Player: []
    Console: []
  #
  # Commands only run when the arena finishes gracefully (the lobby ended, game had started and then finished).
  #
  Finish: 
    Player: []
    Console: []
  #
  # Commands run when the arena ends for whatever reason (also run when the lobby ends due to last player disconnecting).
  #
  End: 
    Player: []
    Console: []
  #
  # Commands run when a player leaves for whatever reason: disconnect, run out of lives, etc.
  #
  Player_Leave: 
    Player: []
    Console: []
    
````