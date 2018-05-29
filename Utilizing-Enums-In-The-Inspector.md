You can add a dropdown list containing the textual elements from an enum to the Inspector. 

## First, create the attribute

### EnumFlagsAttribute.cs

```c#
using UnityEngine;

public class EnumFlagsAttribute : PropertyAttribute
{
    public EnumFlagsAttribute() { }
}
```