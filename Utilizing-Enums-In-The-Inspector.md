You can add a dropdown list containing the textual elements from an enum to the Inspector. 

## Create the Attribute

### EnumFlagsAttribute.cs

```c#
using UnityEngine;

public class EnumFlagsAttribute : PropertyAttribute
{
    public EnumFlagsAttribute() { }
}
```

### EnumFlagsAttributeDrawer.cs

```c#
using UnityEditor;
using UnityEngine;

[CustomPropertyDrawer(typeof(EnumFlagsAttribute))]
public class EnumFlagsAttributeDrawer : PropertyDrawer
{
    public override void OnGUI(Rect _position, SerializedProperty _property, GUIContent _label)
    {
        _property.intValue = EditorGUI.MaskField(_position, _label, _property.intValue, _property.enumNames);
    }
}
```

## Create the Enum

### GamePieceType.cs

```c#
public enum GamePieceType
{
    Chip = 0,
    Club = 1,
    Diamond = 2,
    Heart = 3
}

```


## Mark the Field

Finally, assign the attribute to an enum field on an object that inherits from MonoBehavior to access the dropdown within the Inspector.

### GamePiece.cs

```c#
using System.Collections.Generic;
using UnityEngine;

public class GamePiece : MonoBehaviour
{
    [EnumFlags]
    public GamePieceType Type;

    private void Start()
    {        
        GetSelectedGamePieceType();        
    }

    private void GetSelectedGamePieceType()
    {
        List<int> selectedTypes = new List<int>();
        for(int i = 0; i < System.Enum.GetValues(typeof(GamePieceType)).Length; i++)
        {
            int layer = 1 << i;
            if (((int)Type & layer) != 0)
            {
                selectedTypes.Add(i);
            }
        }

        if(selectedTypes.Count == 0 || selectedTypes.Count > 1)
        {
            throw new UnassignedReferenceException("You must select a single, valid Game Piece Type for each Game Piece object.");
        }

        this.Type = (GamePieceType)selectedTypes[0];
    }
}

```
