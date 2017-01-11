class in [`Systems.StatSystem`](StatSystem)

### Description

Abstract class that Modifies a Stat's Value in order with a Modifier Value.

```csharp
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour {
    void Example() {
         //do example :(
    }
}
```

### Public Variables

| Name | Description |
| :--- | :---------- |
| `OnValueChanged` | `EventHandler` for when the Modifier Value Changes |

### Public Properties

| Name | Description |
| :--- | :---------- |
| `Value` | the Value of this Modifier |
| `Order` | the order in which the Modifier value will be affecting the stat value |
| `Stacks` | `boolean` value whether the Modifier can be stacked with other Modifiers of the same type |

### Public Functions

| Name | Description |
| :--- | :---------- |
| `ApplyModifier` | returns the value of the corresponding mod that effects it |