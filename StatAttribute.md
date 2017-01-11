class in [`Systems.StatSystem`](StatSystem) / Inherits from: [`StatModifiable`](StatModifiable)

### Description

Added Stat Functionality: `Stat Linking with Attributes and Stat Scaling`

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
| `Linker` | Returns total stat linking value |
| `Linkers` | Returns a `List` of Stat Linkers |
| `Level` | Returns the stats current level |

### Public Functions

| Name | Description |
| :--- | :---------- |
| `AddLinker` | Adds the passed in linker to the list of Stat Linkers and updates the total stat linker value |
| `ClearLinkers` | Clears the list of stat linkers and updates the total stat linker value |
| `UpdateLinkers` | Iterates through the list of Stat Linkers and gets the total linker value |
| `ScaleStat` | |
| `ScaleStatToNextLevel` |  |
| `ScaleStatToPrevLevel` |  |

## Inherited Members

### Overrided Public Properties

| Name | Description |
| :--- | :---------- |
| `Base` | returns the stat's `Base` value with the stat's `Level` plus the `Linker`value |