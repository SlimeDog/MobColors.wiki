![MobColors ▪ Manage mob colors and variants](https://user-images.githubusercontent.com/17748923/129453274-c7136967-992d-4f64-ab89-3a9df01e74ab.png)

### How It Works

**MobColors** recolors mobs, using [configured color-schemes](https://github.com/SlimeDog/MobColors/wiki/Configuration), as chunks are generated. Chunk generation is usually triggered by player movement through the world, but can also be forced with [commands](https://github.com/SlimeDog/MobColors/wiki/Commands) or by third-party chunk generators. **MobColors** itself does not generate any chunks; it operates only as new chunks are loaded by player movement, or by commands on previously-generated chunks.

Performance for player-generated chunks is excellent, but for the best player experience, larger regions should be pre-generated using tools such as **[Chunky](https://www.spigotmc.org/resources/chunky.81534/)** (preferred) or **[Chunkmaster](https://www.spigotmc.org/resources/chunkmaster.71351/)** or **[WorldBorder](https://www.spigotmc.org/resources/worldborder-pures-fork.81706/)**. Configuration is world-specific.

Mob-types that do not exist in your server version -- for example, axolotl in MC 1.14.4 -- will throw a console/log warning if enabled, but are otherwise ignored.

**MobColors** is provided for your enjoyment and entertainment. We cannot guarantee that the results will meet your needs or desires.

### Caveats and warnings
⚠️ <u>Unmapped chunks.</u> Mobs in chunks generated before **MobColors** is enabled (or installed) will need to be colored manually with [commands](https://github.com/SlimeDog/MobColors/wiki/Commands). See [World Repair](https://github.com/SlimeDog/MobColors/wiki/World-Repair) for more details.

⚠️ <u>Color remapping cannot be reversed.</u> Always backup the server before using this plugin, and test the functionality before you use it on a production server.

⚠️ <u>Coloring regions and over large distances is a cpu-intensive activity.</u> During that process, TPS may drop well below levels that support interactive play. It should be performed only on a quiescent server, with no players on-line. For the best player experience, worlds should be pre-generated using tools such as **[Chunky](https://www.spigotmc.org/resources/chunky.81534/)** (preferred) or **[Chunkmaster](https://www.spigotmc.org/resources/chunkmaster.71351/)** or **[WorldBorder](https://www.spigotmc.org/resources/worldborder-pures-fork.81706/)**, after **MobColors** has been properly configured. Your test server is your friend.

### Migration from SheepSpawnColors
**SheepSpawnColors** resource has been merged into **MobColors**.
See the [FAQ](https://github.com/SlimeDog/MobColors/wiki/FAQ) for migration instructions.
