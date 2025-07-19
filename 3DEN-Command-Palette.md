The 3DEN Command Palette can be opend with **ALT + SPACE**. It gives you quick access to all commands from the **Menu Strip**, commands only available through the Eden Editor interface such as Layer commands, and enabled you to define own commands or snippets in a global file.

# Adding Commands
There are various ways to add custom commands to the command palette.
## Cfg3DEN - Mod
Custom commands can be defined in **ENH_3DENCommandPalette_Commands** subclass of **Cfg3DEN**.
By default 3den Enhanced comes with on base class that all commands should inherit from to prevent issues.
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
Custom commands can be defined the subclass **ENH_3DENCommandPalette_Commands** in the **description.ext**. Commands added here are available only in the current scenario.
By default 3den Enhanced comes with on base class that all commands should inherit from to prevent issues.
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
        text = "Hello World";
        copyToClipboard = 1;
    };
};
```

## JSON-File - Global
Commands can also be defined in a .json file. These commands are available **globally**.
```json
{
  "Command01":
  {
    "action": "call ENH_fnc_productInfo",
    "description": "Shows the product info.",
    "opensNewWindow": 1,
    "picture": "",
    "text": "Show Product Info",
    "copyToClipboard": false
  },
  "Command02":
  {
    "action": "systemChat ""Hello World""",
    "description": "",
    "opensNewWindow": 0,
    "picture": "a",
    "text": "Hello World",
    "copyToClipboard": true
  }
}
```
