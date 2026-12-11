# skin.plextuary

_An Estuary fork with PM4K optimizations_

## Notes
Plextuary hides the backdrop shadow when you pause playback in PM4K and lets the player interface fade out faster.

Home uses a compact icon bar by default. Focus Settings and press Right to reach Power and Search. To restore the wide menu with text labels, enable **Skin settings → Main menu items → Classic main menu**.

The CoreELEC and CoreELEC CPM builds also show more detail in Player Process Info.

### Custom Exit Menu
#### Kodi 20 and above
* Enable the skin setting "Exit Menu customization"
* Requires the `script.skinvariables` (Skin Variables) plugin to be installed (installation will be offered by Kodi once you visit the exit menu with the skin setting enabled) 
* Plextuary will read includes from `.kodi/addons/ExitMenuAdd.xml` or `.kodi/addons/ExitMenuReplacement.xml`. With the latter completely replacing the supplied Exit Kodi menu with the contents of the XML

#### Kodi 18 and 19
* Enable the skin setting "Exit Menu customization"
* Plextuary will read includes from `.kodi/addons/ExitMenuAdd.xml`

Layout of `ExitMenuAdd.xml`:
```
<?xml version="1.0" encoding="UTF-8"?>
<includes>
    <include name="ExitMenuAdd">
        <item>
            <label>Additional Menu Item!</label>
            <onclick>Meep</onclick>
        </item>
</include>
</includes>
```

Layout of `ExitMenuReplacement.xml`:
```
<?xml version="1.0" encoding="UTF-8"?>
<includes>
    <include name="ExitMenuReplacement">
        <item>
            <label>Menu Item 1!</label>
            <onclick>Meep</onclick>
        </item>
        <item>
            <label>Menu Item 2!</label>
            <onclick>Meep</onclick>
        </item>
    </include>
</includes>
```