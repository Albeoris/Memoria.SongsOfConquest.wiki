Allows you to diversify commander builds by increasing the number of skills available for selection when leveling up.

## Configuration

Some features are **turned off by default**. To change them you need to edit the [[configuration file|Features/Configuration]].

```
[Commanders.LevelUp]

## Allows to override the number of skills available when leveling up.
# Setting type: Boolean
# Default value: false
EnableOverrideSelectableSkillsCount = true

## Change the number of new special skills the hero can learn. Level restrictions will be ignored if skills are not enough.
# Setting type: Int32
# Default value: 1
NewSpecialSkillCount = 3

## Change the number of upgradeable special skills the hero can learn. Level restrictions will be ignored if skills are not enough.
# Setting type: Int32
# Default value: 1
UpgradeSpecialSkillCount = 2

## Change the number of new common skills the hero can learn. Level restrictions will be ignored if skills are not enough.
# Setting type: Int32
# Default value: 1
NewCommonSkillCount = 7

## Change the number of upgradeable common skills the hero can learn. Level restrictions will be ignored if skills are not enough.
# Setting type: Int32
# Default value: 1
UpgradeCommonSkillCount = 2
```