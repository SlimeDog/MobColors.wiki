![MobColors ▪ Manage mob colors and variants](https://user-images.githubusercontent.com/17748923/129453274-c7136967-992d-4f64-ab89-3a9df01e74ab.png)

### Synopsis

```
/mobcolors scan region [ <world> <x> <z> ] [ --all | --leashed | --pets --traders ] [ --mob <mob-type> ]
>mobcolors scan region  <world> <x> <z> [ --all | --leashed | --pets -- traders ] [ --mob <mob-type> ]
```

### Description

The **scan** command scans mobs in the specified world and MC region.

### Required console parameters; optional in-game, if scanning outside the current MC region
<table>
<tr><td> world </td><td> world </td></tr>
<tr><td> x </td><td> region-x </td></tr>
<tr><td> z </td><td> region-z </td></tr>
</table>

### Optional parameters
<table>
<tr><td> --all </td><td> Include leashed and pet mobs </td></tr>
<tr><td> --leashed </td><td> Include leashed mobs </td></tr>
<tr><td> --pets </td><td> Include leashed mobs </td></tr>
<tr><td> --traders </td><td> Include trader llamas (valid only for mob-type llama) </td></tr>
<tr><td> --mob &lt;mob-type&gt;</td><td> Color only the specified mob-type </td></tr>
</table>

🚩 The `--all`, `--leashed`, `--pet`, or `--traders` command flag parameters must be used explicitly to include those types in commands, regardless of [configuration](https://github.com/SlimeDog/MobColors/wiki/Configuration) settings. (Leashed and pet mobs and trader llamas will be included automatically in natural mob generation if the [configuration](https://github.com/SlimeDog/MobColors/wiki/Configuration) options are set to `true`.)

Mob-types are listed in the [configuration](https://github.com/SlimeDog/MobColors/wiki/Configuration).

### Output

Completion message

### Examples

At console
```
>mobcolors scan region world <x> <z>
>mobcolors scan region world <x> <z> --all
>mobcolors scan region world <x> <z> --mob sheep
```

In-game
```
/mobcolors scan region
/mobcolors scan region <world> <x> <z>
/mobcolors scan region <world> <x> <z> --all
/mobcolors scan region <world> <x> <z> --mob sheep
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/MobColors/wiki/Localization).