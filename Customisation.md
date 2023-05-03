<p align="center">
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Customisation#hiding-attributes">Hiding Attributes</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Customisation#hiding-menu-strip-entries">Hiding Menu Strip entries</a>
</p>

# Hiding Attributes
Since 3den Enhanced v5.7 it is possible to remove custom attributes from Eden Editor. This is done through a **userconfig** file.

## Important
* It is recommended to reset the Interface and Debug Options attributes first because once the attributes are hidden, there is no way to reset them!
* Saving a previously created scenario with hidden attributes **will** remove those attribute from entities or mission.sqm if they were previously set!
* Changes to the userconfig always require a restart of Arma 3.

## Location
The userconfig file has to be located in `C:\<WHERE_STEAM_IS_INSTALLED>\Steam\steamapps\common\Arma 3\userconfig` and has to be named `ENH_Config.hpp`.

## Content
See [ENH_Config.hpp](https://github.com/R3voA3/3den-Enhanced/blob/5b6b989fbabbc514a5c9af610f66f3b7f0bd58bc/userconfig/ENH_Config.hpp) for an up-to-date version.

## Setup
1. Copy the content above into a text file
2. Rename the text file to `ENH_Config.hpp` (**Make sure file extensions are showing and you are not renaming the file to `ENH_Config.hpp.txt`)**
3. Copy the file into the path mentioned above
4. Change `//#define` to `#define` to hide an attribute
5. Enable File-Patching in the Arma 3 Launcher

### Show an attribute
`//#define ENH_HIDE_FORCEWALK`

### Hide an attribute
`#define ENH_HIDE_FORCEWALK`

**Note:** By default, all attributes are shown

5. Save the file
6. Start Arma 3 and enjoy!

# Hiding Menu Strip entries
While **Attributes** can be hidden with the help of a userconfig, the **Menu Strip** entries can be hidden from within the game.

1. Open Eden Editor
2. Press CTRL + K
3. Navigate to *Interface* → *Menu Strip Entries*

<p align="center">
  <img src="https://github.com/R3voA3/3den-Enhanced/blob/master/wiki/menuStripEntries.jpg">
</p>

To remove an entry from the **Menu Strip** uncheck the entry in the list. Unchecking folders (no indentation) will also remove all sub-entries inside that folder. 

4. Press *OK*
5. Restart Eden Editor