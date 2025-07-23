The **3DEN Command Palette** gives you quick access to all commands from the **Menu Strip**, commands only available through the Eden Editor interface such as Layer commands, and enables you to define own commands or snippets in a global file.

> [!TIP]
> The 3DEN Command Palette can be opened with **ALT + SPACE** or **CTRL + ALT + SPACE**, the list can be navigated with **ARROW UP/ARROW DOWN** and the selected command can be executed by pressing **ENTER**.

<p align="center">
    <img src="https://github.com/R3voA3/3den-Enhanced/blob/master/images/3dencommandpalette.png">
</p>

# Adding Commands
There are three ways to add custom commands to the command palette.

## Cfg3DEN
Custom commands can be defined in **Cfg3DEN** >> **ENH_3DENCommandPalette_Commands**.
By default 3den Enhanced comes with a base class that all commands should inherit from to prevent issues.

> [!NOTE]
> Commands added here are available globally.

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

## description.ext
Custom commands can be defined the **description.ext** >> **ENH_3DENCommandPalette_Commands**.

> [!NOTE]
> Commands added here are available only in the current scenario.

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
        action = "systemChat 'Hello World'";
        picture = "a3\3den\data\cfg3den\comment\texture_ca.paa";
        text = "Hello World";
        copyToClipboard = 1;
    };
};
```

## JSON-File
Commands can also be defined in a .json file. The path to the file is defined in the **Eden Editor Preferences** >> **Interface** >> **Command Palette Path**

> [!NOTE]
> Commands added here are available globally.

An example Path could be:
`C:\ENH_Command_Palette_Commands.json`

> [!IMPORTANT]
> For the JSON file to work you need the Pythia Extention. 
You can get from the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=1751569185).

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
    "action": "systemChat 'Hello World'",
    "description": "",
    "opensNewWindow": 0,
    "picture": "a3\\3den\\data\\attributes\\combopreview\\view_ca.paa",
    "text": "Hello World",
    "copyToClipboard": 1
  }
}
```

## Properties
All three options share the same properties.

- action: STRING - A string defining the action or the text that is copied.
- description: STRING - A short description of the command, displayed underneath the title and in the tooltip. It's automatically set if empty.
- opensNewWindow: INTEGER - Appends "..." to the command title indicating that this will open a new window.
    - 1 - Enabled
    - 0 - Disabled
- Picture: STRING - An icon displayed in front of the command title.

> [!IMPORTANT]
> In the JSON file, the backslashes need to be escaped with a second backslash **\\**

- text: STRING - A string defining the name of the command
- copyToClipboard: INTEGER - If enabled, the **action** string will just be copied to the clipboard, useful for snippets
    - 1 - Enabled
    - 0 - Disabled

## Command Priority
Commands in the palette are sorted first by their priority (how often they have been used) and then alphabetically. In order to reset the priority navigate to **Menu Strip** >> **Tools** >> **Reset Command Priority**. Of course you can also access this through the **Command Palette** directly.