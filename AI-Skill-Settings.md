> [!TIP]
> Read [Arma 3: AI skill](https://community.bohemia.net/wiki/Arma_3:_AI_Skill) for a general explanation.

There are multiple ways to adjust the AI difficulty in a scenario from within the editor.

<p align="center">
    <img src="https://github.com/R3voA3/3den-Enhanced/blob/master/images/AISkill.png">
</p>

# Vanilla AI skill unit attribute
This attribute sets the **_General_** skill of the AI unit.

> [!IMPORTANT]
> While this attribute gets overwritten by the 3den Enhanced **_General_** attribute, both attributes should not be used at the same time.

# 3den Enhanced's AI skill settings
These attributes allow for a finer control of the sub skills of each AI.

> [!TIP]
> By default all values are set to 50 %. This is the default value and has no effect. In order to set 50 % type in 49.9 % for example. To disable the attribute type in 50 % again.

> [!IMPORTANT]
> As shown above the skill level of each subskill is a mix of difficulty/server settings and editor settings. So setting **_AimingAccuracy_** to 0.5 may result in a different skill level.

# 3den Enhanced's Dynamic AI skill
The Dynamic Skill attribute in the multiplayer section is another way to influence the AI skill level (MP only). It adjusts the AI skill based on the set range and the player count. This change is applied after all above mentioned changes were applied.

# Example
The following example shows the resulting values.

## Settings
| Setting      | Value      |
| ------------- | ------------- |
| Mode | Singleplayer |
| Difficulty Setting Skill | 1 |
| Difficulty Setting Precision | 1 |
| Skill Type Precision | General |

## Test

| Setting      | Value      |
| ------------- | ------------- |
| Without using an attribute the final skill value is | 0.75 |
| Setting the vanilla attribute to 25 % | 0.625 |
| Setting both 3den Enhanced General skill and vanilla attribute to 25 % | 0.625 |
| Setting only 3den Enhanced's General skill attribute to 25 % | 0.625 |


