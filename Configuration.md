## Configuration
The plugin config file (located in plugins/ServerStonker/config.yml) should look like this:
```yml
blocks-radius: 48 # Prevent mobs getting killed while players are in the radius (Default: 48 / 3 Chunks)
auto-save: 1 # Save Progress automatically every x Minutes
schedule-duration: 30 # Kill entities in unloaded chunks automatically every x Seconds
schedule-log: false # Logs the schedule
mob-movement: false # Enable Mob Move
mob-interaction: false # Enable Mob Interact
natural-spawn: false # Enable Mob Spawn Naturally
chunk-spawn: false # Enable Mob Spawn while player generates a chunk
spawner-spawn: false # Enable Mob spawn from spawner
worlds: # Enable Entity Cleaner at specified world
- world
whitelist-mob: # Prevent specified Mob getting killed or removed while plugin is running
- VILLAGER
whitelist-tamed-mob: # Prevent specified Tamed Mob getting killed or mob movement's getting removed while plugin is running
- WOLF
- HORSE
whitelist-mob-ai: [] # Prevent specified Mob's AI getting removed while plugin is running
whitelist-tamed-mob-ai: # Prevent specified Tamed Mob's AI getting removed while plugin is running
- WOLF
- HORSE
unload-chunk: true # Unload chunk when they're no players in the radius
# More information at https://github.com/Raznar-Lab/ServerStonker/wiki
```
- `block-radius` - this determines how much block around every online player should the plugin disables mob despawning. <br />
**Example:** If this is set to 100, then the plugin will not despawn entities if a player is standing 100 blocks around the entity. <br />
**Default:** 48 blocks or 3 chunks <br />
**Type:** [Integer](https://en.wikipedia.org/wiki/Integer) (NUMBERS)
- `auto-save` - this determines how many minutes should the plugin save every world in the server. <br />
**Example:** If this is set to 3 minutes, then the plugin will save every world every 3 minutes. <br />
**Default:** 1 (minute) <br />
**Type:** [Integer](https://en.wikipedia.org/wiki/Integer) (NUMBERS)
- `schedule-duration` - this determines how many seconds should the plugin despawn every entity in an unloaded chunk (or if the mob is not near a player). <br />
**Example:** If this is set to 10, then the plugin will despawn every entity in an unloaded chunk every 10 seconds. <br />
**Default:** 30 (seconds) <br />
**Type:** [Integer](https://en.wikipedia.org/wiki/Integer) (NUMBERS)
- `schedule-log` - this determines if the plugin should log a message to the console everytime the plugin clear entities in an unloaded chunk. <br />
**Example:** true = log a message when the plugin clear entities in an unloaded chunk, and vice versa. <br />
**Default:** false <br />
**Type:** [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) (`true` or `false`)
- `mob-movement` - this determines whether or not the plugin should enable mob movement on entity spawn. <br />
**Example:** false = enable mob movement, true = disable mob movement when an entity spawn. <br />
**Default:** false <br />
**Type:** [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) (`true` or `false`)
- `mob-interaction`- this determines if the plugin should enable mob interacting with it's environment. <br />
**Example:** false = disable mob interacting with it's environment, and vice versa. <br />
**Default:** false <br />
**Type:** [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) (`true` or `false`)
- `natural-spawn` - this determines if the plugin should enable natural mob spawning <br />
**Example:** false = disable natural mob spawning, and vice versa <br />
**Default:** false <br />
**Type:** [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) (`true` or `false`)
- `chunk-spawn` - this determines if the plugin should enable mob spawning while a player generates a chunks <br />
**Example:** false = disable mob spawning while a player generates a chunk, and vice versa <br />
**Default:** false <br />
**Type:** [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) (`true` or `false`)
- `spawner-spawn` - this determines if the plugin should enable mob spawning if the mob is spawned by a spawner. <br />
**Example:** false = disable mob spawning from spawners, true = enable mob spawning from spawners <br />
**Default:** false <br />
**Type:** [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) (`true` or `false`)
- `worlds` - this is the list of world(s) that the plugin should enable entity clearing <br />
**Example:** if you add the world - `someworldname`, the plugin will clear the entities from that world. <br />
**Default:** `world` <br />
**Type:** [String](https://en.wikipedia.org/wiki/String_(computer_science)#:~:text=A%20string%20datatype%20is%20a,idea%20of%20a%20formal%20string.&text=The%20syntax%20of%20most%20high,a%20literal%20or%20string%20literal.)
- `whitelist-mob` - this is the list of entity names, or we call it [entity types](https://helpch.at/docs/1.12.2/org/bukkit/entity/EntityType.html) that the plugin won't kill/remove/clear. <br />
**Example:** if you add `ARMOR_STAND`, the plugin will prevent despawning/killing armor stands. <br />
**Default:** `VILLAGER` <br />
**Type:** [EntityType](https://helpch.at/docs/1.12.2/org/bukkit/entity/EntityType.html)
- `whitelist-tamed-mob` - this will prevent the specified tamed mob(s) from getting killed and will prevent it's movement from getting removed. <br />
**Example:** if you add `WOLF`, the plugin will not kill the entity or remove the entity's movement <br />
**Default:** `WOLF, HORSE` <br />
**Type:** [EntityType](https://helpch.at/docs/1.12.2/org/bukkit/entity/EntityType.html)
- `whitelist-mob-ai` - this will prevent the specified mob(s) from getting it's AI (or movement) removed. <br />
**Example:** if you add `ZOMBIE`, the plugin will ignore zombies from getting it's AI or movement removed. <br />
**Default:** `[]` <br />
**Type:** [EntityType](https://helpch.at/docs/1.12.2/org/bukkit/entity/EntityType.html)
- `whitelist-tamed-mob-ai` - this is the same with `whitelist-mob-ai` above ^ but with tamed mobs. <br />
**Example:** if you add `WOLF`, the plugin will ignore wolfs from getting it's AI or movement removed. <br />
**Default:** `WOLF, HORSE` <br />
**Type:** [EntityType](https://helpch.at/docs/1.12.2/org/bukkit/entity/EntityType.html)
- `unload-chunk` - this enable/disable the unloading chunk system. (see) <br />
**Example:** false = disables the unloading chunk system, true = enables the unloading chunk system <br />
**Default:** `true` <br />
**Type:** [Boolean](https://en.wikipedia.org/wiki/Boolean_data_type) (`true` or `false`)
### 🎉 You've made it to the end of the config! Yaay 🎉