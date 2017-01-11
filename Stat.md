class in [`Systems.StatSystem`](StatSystem)

### Description

Base Class for Stat

```csharp
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour {
    public Stat health;
    void Example() {
        health = new Stat("Health", 100);
        //health.Name = "Health"
        //health.Base = 100
        //health.Value = 100
    }
}
```

### Public Properties

| Name | Description |
| :--- | :---------- |
| `Name` | returns the name of the stat |
| `Value` | returns the base value of the stat |
| `Base` | returns the base value of the stat |

## Inherited Members

### Public Functions

| Name | Description |
| :--- | :---------- |
| `ToString` | Returns the name of the stat and base value |