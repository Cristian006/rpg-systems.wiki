class in [`Systems.StatSystem`](StatSystem) / Inherits from: [`StatModifiable`](StatModifiable)

### Description

Added Stat Functionality: `Stat Linking with Attributes and Stat Scaling`

```csharp
using UnityEngine;
using System.Collections;
using Systems.StatSystem;

public class ExampleStatCollection : StatCollection {
    protected override void ConfigureStats()
    {
        //creating an attribute: Stamina. With a base value of 3.
        var stamina = CreateOrGetStat<StatAttribute>(StatType.Stamina);
        stamina.Name = "Stamina";
        stamina.Base = 3;
        
        //creating a second attribute: Endurance. With a base value of 6.
        var endurance = CreateOrGetStat<StatAttribute>(StatType.Endurance);
        endurance.Name = "Endurance";
        endurance.Base = 6;

        //creating a StatRegeneratable: Health. With a base value of 100.
        var health = CreateOrGetStat<StatRegeneratable>(StatType.Health);
        health.Name = "Health";
        health.Base = 100;
        health.BaseSecondsPerPoint = 100; //one point will regenerate every 100 seconds
        
        //this adds the link between a stat and attribute with a ratio of 10.
        health.AddLinker(new ExampleStatLinker(CreateOrGetStat<StatAttribute>(StatType.Stamina), 10f));

        //this is an example of using a secondary stat linker to affect the health's secondary stat; the regen ability.
        health.AddLinker(new ExampleStatLinker(CreateOrGetStat<StatAttribute>(StatType.Endurance), 5f, true)); //setting true means this is a secondary stat linker.

        //this updates the stat's linkers and modifies the stat's value
        health.UpdateLinkers();

        //restores the health back to new Max value after updating the stat's linker value
        health.RestoreCurrentValueToMax();
    }
}
```

### Public Properties

| Name | Description |
| :--- | :---------- |
| `Linker` | Returns total stat linking value |
| `Linkers` | Returns a `List` of Stat Linkers |
| `Level` | Returns the stats current level |

### Public Functions

| Name | Description |
| :--- | :---------- |
| `AddLinker` | Adds the passed in linker to the list of Stat Linkers and updates the total stat linker value |
| `ClearLinkers` | Clears the list of stat linkers and updates the total stat linker value |
| `UpdateLinkers` | Iterates through the list of Stat Linkers and gets the total linker value |
| `ScaleStat` | Scales the stat's variables with a given level |
| `ScaleStatToNextLevel` | Scales the stat's variables to the next level |
| `ScaleStatToPrevLevel` | Scales the stat's variables back to the previous level |

## Inherited Members

### Overrided Public Properties

| Name | Description |
| :--- | :---------- |
| `Base` | returns the stat's `Base` value with the stat's `Level` plus the `Linker`value |