This script resides on the game object to lerp.

```c#
using UnityEngine;

[ExecuteInEditMode]
public class LerpDemo : MonoBehaviour
{
    [SerializeField]
    private Transform startCube;
    [SerializeField]
    private Transform endCube;

    /*
     * As this value moves from 0 toward 1, this game object moves toward and
     * rotates in the same direction as the endCube.
     */
    [SerializeField]
    [Range(0f, 1f)]
    private float lerpPercent = 0.5f;

    private void Update()
    {
        transform.position = Vector3.Lerp(startCube.position, endCube.position, lerpPercent);
        transform.rotation = Quaternion.Lerp(startCube.rotation, endCube.rotation, lerpPercent);
    }
}

```

The value of `lerpPercent` moves the object between the two objects loaded into `startCube` and `endCube`.