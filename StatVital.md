class in [`Systems.StatSystem`](StatSystem) / Inherits from: [`StatAttribute`](StatAttribute)

### Description

Added Stat Functionality: `Stat's Current Value`

```csharp
using UnityEngine;
using System.Collections;
using Systems.EntitySystem;

public class MyEntity : Entity 
{
    public virtual void TakeDamage(int amount)
    {
        if (GetStat<StatVital>(StatType.Armor).Value > 0)
        {
            int amountToTakeFromArmor = (int)(amount * (0.01f * GetStat<StatAttribute>(StatType.ArmorProtection).Value));
            int amountToTakeFromHealth = (amount - amountToTakeFromArmor);
            int amountLeft = 0;

            if (GetStat<StatVital>(StatType.Armor).Value >= amountToTakeFromArmor)
            {
                GetStat<StatVital>(StatType.Armor).Value -= amountToTakeFromArmor;
            }
            else
            {
                amountLeft = amountToTakeFromArmor - GetStat<StatVital>(StatType.Armor).Value;
                GetStat<StatVital>(StatType.Armor).Value = 0;
            }

            GetStat<StatVital>(StatType.Health).Value -= (amountToTakeFromHealth + amountLeft);
        }
    }
}
```
### Public Variables
| Name | Description |
| :--- | :---------- |
| `OnCurrentValueChanged` | `EventHandler` for when the stat's current value changes |

### Public Properties

| Name | Description |
| :--- | :---------- |
| `Max` | Returns the stats Value |

### Public Functions

| Name | Description |
| :--- | :---------- |
| `RestoreCurrentValueToMax` | Sets the stat's current value back to the stat's max value |

## Inherited Members

### Overrided Public Properties

| Name | Description |
| :--- | :---------- |
| `Value` | Hides the base Value Property and returns the stat's `currentValue` |