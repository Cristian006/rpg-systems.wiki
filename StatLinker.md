class in [`Systems.StatSystem`](StatSystem)

### Description

Abstract class that Links one Stat to another Attribute.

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
| `OnValueChanged` | `EventHandler` for when the Linker Value Changes |


### Public Properties

| Name | Description |
| :--- | :---------- |
| `SecondaryStatLinker` | returns `bool` if its a secondary stat linker |
| `StatThatsLinking` | the stat that this Linker is affecting |
| `Value` | `abstract` - the Linker Value for this Link |