![MobColors ▪ Manage mob colors and variants](https://user-images.githubusercontent.com/17748923/129453274-c7136967-992d-4f64-ab89-3a9df01e74ab.png)

### Frequently Asked Questions

New questions are added to the FAQs when appropriate,
or incorporated directly into the existing documentation.

### Migration from **SheepSpawnColors**
Our **SheepSpawnColors** resource has been merged into **MobColors**.
These are the migration steps.
- Stop the server
- Delete the plugins/SheepSpawnColors-_version_.jar file
- Leave the plugins/SheepSpawnColors/config.yml and plugins/SheepSpawnColors/messages.yml files for reference 
- Install **MobColors** per the [Installation](https://github.com/SlimeDog/MobColors/wiki/Installation) instructions
- Copy the **SheepSpawnColors** configuration lines below `color-schemes:` into the **MobColors** `sheep:` configuration section, below `include-pets:`
- Remember to indent the lines appropriately, to conform with YAML requirements, per the examples in the **MobColors** configuration
- Set the **MobColors** sheep configuration `enabled: true`
- Start the server