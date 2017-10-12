# Welcome to the BnS-Tools wiki!

## `.xmlpatch` file format:
* It's actually just an INI file, where:
  * [Section] name will be the `Search for` string.
  * Replace=**Value** will be the `Replace with` **Value** string.
* The string search is case-sensitive.


### Example:
To make a patch info file for BnSDat-Automation that turn on DPS Meter:
```ini
[<option name="show-public-zone" value="n" />]
Replace=<option name="show-public-zone" value="y" />
[<option name="show-party-4-dungeon-and-cave" value="n" />]
Replace=<option name="show-party-4-dungeon-and-cave" value="y" />
[<option name="show-party-6-dungeon-and-cave" value="n" />]
Replace=<option name="show-party-6-dungeon-and-cave" value="y" />
[<option name="show-field-zone" value="n" />]
Replace=<option name="show-field-zone" value="y" />
[<option name="show-classic-field-zone" value="n" />]
Replace=<option name="show-classic-field-zone" value="y" />
[<option name="show-faction-battle-field-zone" value="n" />]
Replace=<option name="show-faction-battle-field-zone" value="y" />
```
It will search for `<option name="show-public-zone" value="n" />` then replace them with `<option name="show-public-zone" value="y" />` and go on.