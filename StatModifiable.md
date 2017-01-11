class in [`Systems.StatSystem`](StatSystem) / Inherits from: [`Stat`](Stat)

### Description

Added Stat Functionality: `Temporary Stat Value Modification`

```csharp
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour {
    void Example() {
        //do Example cristian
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
| `Value` | Returns the base value of the stat with the added stat modification value |