The 3DEN Command Palette can be opend with **ALT + SPACE**. It gives you quick access to all commands from the **Menu Strip**, commands only available through the Eden Editor interface such as Layer commands, and enabled you to define own commands or snippets in a global file.

# Adding Commands
There are various ways to add custom commands to the command palette.
## Cfg3DEN - Mod
Custom commands can be defined in **Cfg3DEN** >> **ENH_3DENCommandPalette_Commands**.
By default 3den Enhanced comes with on base class that all commands should inherit from to prevent issues.

Example:
```c++
class Cfg3DEN
{
    class ENH_3DENCommandPalette_Commands
    {
        class ENH_Command_Base
        {
            action = "";
            description = "";
            opensNewWindow = 0;
            picture = "";
            text = "";
            copyToClipboard = 0;
        };
    };
};
```

## description.ext - Scenario
Custom commands can be defined the *description.ext** >> **ENH_3DENCommandPalette_Commands**. Commands added here are available only in the current scenario.
By default 3den Enhanced comes with on base class that all commands should inherit from to prevent issues.

Example:
```c++
class ENH_3DENCommandPalette_Commands
{
    class ENH_Command_Base
    {
        action = "";
        description = "";
        opensNewWindow = 0;
        picture = "";
        text = "";
        copyToClipboard = 0;
    };
    class ENH_ShowProductInfo: ENH_Command_Base
    {
        action = "call ENH_fnc_productInfo";
        text = "Show Product Info";
    };
    class ENH_HelloWorld: ENH_Command_Base
    {
        action = "systemChat ""Hello World""";
        picture = "a3\3den\data\cfg3den\comment\texture_ca.paa";
        text = "Hello World";
        copyToClipboard = 1;
    };
};
```

## JSON-File - Global
Commands can also be defined in a .json file. These commands are available **globally**. The path to the file is defined in the **Eden Editor Preferences** >> **Interface** >> **Command Palette Path**

An example Path could be:
> C:\Users\<USERNAMER>\Dokumente\Arma 3 - Other Profiles\<PROFILENAME>\ENH_Command_Palette_Commands.json

> [!IMPORTANT]
> For the JSON file to work you need the Pythia Extensen. You can get it here [https://steamcommunity.com/sharedfiles/filedetails/?id=1751569185 Steam Workshop]

Example:
```json
{
  "Command01":
  {
    "action": "call ENH_fnc_productInfo",
    "description": "Shows the product info.",
    "opensNewWindow": 1,
    "picture": "a3\\3den\\data\\attributes\\guerallegiance\\friendly_ca.paa",
    "text": "Show Product Info",
    "copyToClipboard": 0
  },
  "Command02":
  {
    "action": "systemChat ""Hello World""",
    "description": "",
    "opensNewWindow": 0,
    "picture": "a3\\3den\\data\\attributes\\combopreview\\view_ca.paa",
    "text": "Hello World",
    "copyToClipboard": 1
  }
}
```
