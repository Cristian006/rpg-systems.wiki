namespace [`Systems.StatSystem`](StatSystem)

### Description

This system handles what makes up a working stat collection in game for any object needing a set of stats.

### Editor

This system comes with a Stat Type Editor Window to use with Unity.
Use the editor window to create more stat types to use in the Stat Database.

Open Editor:

- `Ctr + Shift + T`
- `Window > Systems > Stat Type Editor`

### Contents

1. [Interfaces][1]
    - All interfaces used in stat system
1. [Enumerations][2]
    - All Enumerations used in stat system
1. [Stat][3]
    - Stat and all of its extentions
1. [Stat Modifiers][4]
    - Stat Modifiers and all of its example extentions
1. [Stat Linkers][5]
    - Stat Linker and all of its extentions
1. [Stat Collection][6]
    - The Stat Container class which holds the list of stats for an entity

### Interfaces

| Class Name | Description |
| :--------- | :---------- |
| [[IStatModifiable|IStatModifiable]] | Interface for an object to accept a [`StatModifier`][3]. |
| [[IStatValueChanged|IStatValueChanged]] | Interface for an object which needs an Event for other objects to subscribe to when its Value Changes. |
| [[IStatCurrentValueChanged|IStatCurrentValueChanged]] | Interface for an object which needs an Event for other objects to subscribe to when its Current Value Changes. |
| [[IStatLinkable|IStatLinkable]] | Interface for an object to accept a [`StatLinker`][4]. |
| [[IStatScalable|IStatScalable]] | Interface for an object that needs to scale itself based on an `int` value; in this case, a Stat's Level. |
| [[IStatRegeneratable|IStatRegeneratable]] | Interface for an object that will have the added ability to regenerate a point value over time. |

### Enumerations

| Name | Description |
| :--- | :---------- |
| [[StatType|StatType]] | Enum that holds all of the different stat types available in this Stat System |

### Stat

| Class Name | Description |
| :--------- | :---------- |
| [[Stat|Stat]] | Base Stat Class |
| [[StatModifiable|StatModifiable]] | Adds Stat Modifications |
| [[StatAttribute|StatAttribute]] | Adds Stat Linking and Stat Scaling |
| [[StatVital|StatVital]] | Adds a Current Value variable to the stat |
| [[StatRegeneratable|StatRegeneratable]] | Adds regeneration ability to Stat |

### Stat Modifiers

| Class Name | Description |
| :--------- | :---------- |
| [[StatModifier|StatModifier]] | Base Stat Modification Class |
| [[StatModBaseAdd|StatModBaseAdd]] | Adds the Mod Value to the Base Value of the stat with an Order of 2. |
| [[StatModBasePercent|StatModBasePercent]] | Adds a Percentage of the Base Stat Value back to the stat with an Order of 1. |
| [[StatModTotalAdd|StatModTotalAdd]] | Adds the Mod Value to the Total Stat Value of the stat with an Order of 4. |
| [[StatModTotalPercent|StatModTotalPercent]] | Adds a Percentage of the Total Stat Value back to the stat with an Order of 3. |

### Stat Linkers

| Class Name | Description |
| :--------- | :---------- |
| [[StatLinker|StatLinker]] | Links one Stat to another Attribute. Base Stat Linker Class. |

### Stat Collection

| Class Name | Description |
| :--------- | :---------- |
| [[StatCollection|StatCollection]] | Abstract class that holds a collection of configurable Stats. |

[1]: #interfaces
[2]: #enumerations
[3]: #stat
[4]: #stat-modifiers
[5]: #stat-linkers
[6]: #stat-collections