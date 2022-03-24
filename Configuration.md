![MobColors ▪ Manage mob colors and variants](https://user-images.githubusercontent.com/17748923/129453274-c7136967-992d-4f64-ab89-3a9df01e74ab.png)

### Configuration

The [current default configuration file](https://github.com/SlimeDog/MobColors/blob/master/src/main/resources/config.yml) may be found on [GitHub](https://github.com/SlimeDog/MobColors/blob/master/src/main/resources/config.yml).
The configuration options may be changed to reflect your preferences.

**Recommendation**: Save a backup of the file before you change it.

### How to

* Edit <u>_plugins/MobColors/config.yml_</u> to suit your preferences.
* Reload **MobColors** or restart the server.

The configuration file must contain [valid YAML](http://www.yamllint.com).

&#128681; YAML errors in the configuration may cause **AggressiveAnimals** to be disabled, depending on their severity.
Check the log, correct the errors and restart the server.

### Configuration parameters
<table>
<tr><td><b>parameter&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><b>default</b></td><td><b>description</b></td></tr>
<tr><td> check-for-updates </td><td> true </td><td> If you do not want available updates announced in the console log, you may disable it. </td></tr>
<tr><td> enable-metrics </td><td> true </td><td> By default, the plugins collects and transmits anonymous statistics to bstats.org. Data collection may be disabled here, or generally in bStats/config.yml.</td></tr>
<tr><td> <i>mob-type</i> </td><td> </td><td> One of the supported mob-types. </td></tr>
<tr><td> <i>mob-type</i>.enabled </td><td> false </td><td> Each mob-type must be explicitly enabled. They are disabled by default, to avoid surprises and minimize impact. </td></tr>
<tr><td> <i>mob-type</i>.include-leashed </td><td> false </td><td> Include leashed mobs in the scheme for natural mob generation. Use the similar flag parameter in commands. </td></tr>
<tr><td> <i>mob-type</i>.include-pets </td><td> false </td><td> Include MyPet pets in the scheme in the scheme for natural mob generation. Use the similar flag parameter in commands. </td></tr>
<tr><td> <i>mob-type</i>.include-traders </td><td> false </td><td> Include trader llamas in the scheme in the scheme for natural mob generation. Use the similar flag parameter in commands. Valid only for mob-type llama, of course). </td></tr>
<tr><td> <i>mob-type</i>.default </td><td> vanilla </td> <td> The default scheme, which represents the vanilla probabilities. If omitted, the vanilla defaults will be used. </td></tr>
<tr><td> <i>mob-type</i>.default.probabilities </td><td> vanilla </td> <td> Probabilities may be changed from the vanilla defaults. Probabilities must sum to 1.0. </td></tr>
<tr><td> <i>mob-type.scheme-name</i> </td><td> vanilla </td> <td> A defined color/variant scheme. Multiple schemes may be defined. </td></tr>
<tr><td> <i>mob-type.scheme-name</i>.probabilities </td><td> vanilla </td> <td> Probabilities for a defined scheme. Probabilities must sum to 1.0. </td></tr>
<tr><td> <i>mob-type.scheme-name</i>.enabled-worlds </td><td> none </td> <td> The defined scheme will be applied only in listed worlds. The default scheme will be applied in all other worlds. </td></tr>
</table>
<!--

-->

**Recommendation**: Save a backup of the file before you change it.

### How to

* Edit <u>_plugins/MobColors/config.yml_</u> to suit your preferences.
* Reload **MobColors** or restart the server.

The configuration file must contain [valid YAML](http://www.yamllint.com).

&#128681; YAML errors in the configuration may cause **MobColors** to be disabled, depending on their severity.
Check the log, correct the errors and restart the server.