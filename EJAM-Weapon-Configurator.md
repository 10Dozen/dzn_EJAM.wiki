- [Launching](https://github.com/10Dozen/dzn_EJAM/wiki/EJAM-Weapon-Configurator#launching)
- [Searching](https://github.com/10Dozen/dzn_EJAM/wiki/EJAM-Weapon-Configurator#searching)
- [Configuring](https://github.com/10Dozen/dzn_EJAM/wiki/EJAM-Weapon-Configurator#configuring)
- [Setup server](https://github.com/10Dozen/dzn_EJAM/wiki/EJAM-Weapon-Configurator#setup-server)

### Launching

To open EJAM Weapon Configurator open scripting console and execute: `call dzn_EJAM_Configure`
<br>After closing the console Configurator window will be displayed:
![](https://raw.githubusercontent.com/10Dozen/dzn_EJAM/master/source/resources/20180825013447_1.jpg?raw=true)

### Searching
Type weapon name in "Filter..." field and press Enter (or NumEnter) to start searching.
<br>You may search several names same time by using `|` symbol between options, e.g.: `M16A1|M16A2|M60` - will result in filtering by `M16A1`, `M16A2` and `M60` strings and return all primary weapons that contain given strings in the name.

### Configuring
![](https://raw.githubusercontent.com/10Dozen/dzn_EJAM/master/source/resources/20180825013549_1.jpg?raw=true)
Select weapon to configure and drag sliders to positions you want. When ready - click button:

| Button | Description |
| :--- | :--- |
| `SAVE` | Save current weapon configuration to `Weapon settings` CBA setting |
| `COPY` | Copy current weapon configuration (also copies to clipboard) |
| `PASTE` | Aplies and saves previously copied weapon config to current weapon. You can also apply copied settings by double clicking weapon names in the list.  |
| `RESET` | Resets current weapon configuration and removes weapon from `Weapon settings` |

When done - click `CLOSE` button - all settings already saved in Addon Settings.

### Setup server
You can apply `Weapon settings` to server by copy-pasting local `Weapon Settings` string value to SERVER tab of Addon Settings when logged in.