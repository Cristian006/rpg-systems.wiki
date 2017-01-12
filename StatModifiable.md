class in [`Systems.StatSystem`](StatSystem) / Inherits from: [`Stat`](Stat)

### Description

Added Stat Functionality: `Temporary Stat Value Modification`

```csharp
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour 
{
    //random reference to any object of type entity that has a stat collection class
    Entity entity;
    
    void Example() 
    {
        //adds some example modifiers to the entity's health stat
        entity.Stats.GetStat<StatRegeneratable>(StatType.Health).AddModifier(new StatModBasePercent(1f, false));
        entity.Stats.GetStat<StatRegeneratable>(StatType.Health).AddModifier(new StatModBaseAdd(50f));
        entity.Stats.GetStat<StatRegeneratable>(StatType.Health).AddModifier(new StatModBaseAdd(1.0f));

        //updates the health stat's modifier value hence - increasing the health's overall value.
        entity.Stats.GetStat<StatRegeneratable>(StatType.Health).UpdateModifiers();
    }
}
```

### Public Properties

| Name | Description |
| :--- | :---------- |
| `Modifier` | Returns total stat modification value |

### Public Functions

| Name | Description |
| :--- | :---------- |
| `AddModifier` | Adds the passed in modifier to the list and updates the total modifier value |
| `RemoveModifier` | Removes the passed in modifier |
| `ClearModifier` | Clears the list of modifiers and updates the total modifier value |
| `UpdateModifiers` | Iterates through the list of Stat Modifiers and gets the total modifier value |

## Inherited Members

### Overrided Public Properties

| Name | Description |
| :--- | :---------- |
| `Value` | Returns the `Base` value of the stat with the added `Modifier` value |