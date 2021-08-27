![MobColors ▪ Manage mob colors and variants](https://user-images.githubusercontent.com/17748923/129453274-c7136967-992d-4f64-ab89-3a9df01e74ab.png)

As a consequence of the way world creation and chunk generation work, **MobColors** cannot automatically color mobs in the chunks that are initially generated on world creation. The newly-created chunks are generated before **MobColors** can access them. They must be reset manually (and since these chunks are most likely in the world spawn area, you probably do want them reset).

Similarly, mobs in existing chunks in imported worlds will not be automatically colored by **MobColors**. They must be colored manually.

Finally, it should go without saying, but we will anyway: Changes of this magnitude should always be performed first on a test server, in order to verify that the results meet expectations. We strongly recommend saving a server backup before installing and using any new plugin.

### Initial steps, before making world repairs
- Make a backup of the server data.
- Configure **MobColors** to color the mob-types you desire.
See [Configuration](https://github.com/SlimeDog/MobColors/wiki/Configuration).
- Start the server.
- Create the target world. For **Multiverse-Core**, the command is:
  > mv create _**name_of_target_world**_ normal -s _**seed**_
- Adjust the world settings as desired. In changes are made, remember to reload the settings. For **Multiverse-Core**, the command is:
  > mv reload
- Stop the server.
- Save a backup of the server data.

### World Repair Option 1: **MobColors** commands
After the target world has been generated, identify the initially-created regions. These may be found in the region subdirectory of the world directory. They will be of the form _**world**_/region/r._**x**_._**z**_.mca.

For each region, execute
> mobcolors color region _**world**_ _**x**_ _**z**_

The commands may be executed in-game or at the console.

### World Repair Option 2: Region deletion
After the target world has been generated, the initial chunks may be removed and regenerated.

This procedure must be executed while the server is stopped.

- Verify that the server is stopped, and that a backup of the server data has been saved.
- Remove all MC regions of the target world. For **Linux**, the command is:
  > rm _**name_of_target_world**_/entities/*
  > rm _**name_of_target_world**_/poi/*
  > rm _**name_of_target_world**_/region/*
- Start the server. The initial chunks will be regenerated, and configured mob-types will be colored by **MobColors**.
