class in [`Systems.StatSystem`](StatSystem) / Inherits from: [`StatAttribute`](StatAttribute)

### Description

Added Stat Functionality: `Stat's Current Value`

```csharp
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour {
    void Example() {
        //do Example cristian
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