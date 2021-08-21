![MobColors ▪ Manage mob colors and variants](https://user-images.githubusercontent.com/17748923/129453274-c7136967-992d-4f64-ab89-3a9df01e74ab.png)

### Synopsis

```
/mobcolors color radius <x> <z>
```

### Description

The **color** command colors mobs in the specified radius around the invoker.

### Required in-game parameters
<table>
<tr><td> x </td><td> x distance </td></tr>
<tr><td> z </td><td> z distance </td></tr>
</table>
### Optional in-game parameters
<table>
<tr><td> --all </td><td> Include leashed and pet mobs. </td></tr>
<tr><td> --leashed </td><td> Include leashed mobs. </td></tr>
<tr><td> --pets </td><td> Include leashed mobs. </td></tr>
<tr><td> --mob </td><td> Color only the specified mob-type. Mob-types are listed in the [configuration](https://github.com/SlimeDog/MobColors/wiki/Configuration). </td></tr>
</table>
Leashed and pet mobs may be included automatically through [configuration](https://github.com/SlimeDog/MobColors/wiki/Configuration).

### Output

Completion message

### Examples

In-game
```
/mobcolors color radius <x> <z>
/mobcolors color radius <x> <z> --all
/mobcolors color radius <x> <z> --mob sheep
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/MobColors/wiki/Localization).