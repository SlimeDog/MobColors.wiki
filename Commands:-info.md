![MobColors ▪ Manage mob colors and variants](https://user-images.githubusercontent.com/17748923/129453274-c7136967-992d-4f64-ab89-3a9df01e74ab.png)

### Synopsis

```
/mobcolors info [ world ] [ --mob <mob-type> ]
```

### Description

The **info** command lists color-schemes for enabled mob-types in each world, optionally in a single world.

### Optional parameters
<table>
<tr><td> world </td><td> List color-schemes only for the specified world </td></tr>
<tr><td> --mob &lt;mob-type&gt; </td><td> List color-schemes only for the specified mob-type </td></tr>
</table>

### Output

List of enabled mob-types and color-schemes, per world.

### Examples

```
/mobcolors info
/mobcolors info world
/mobcolors info world --mob axolotl
/mobcolors info --mob axolotl
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/MobColors/wiki/Localization).