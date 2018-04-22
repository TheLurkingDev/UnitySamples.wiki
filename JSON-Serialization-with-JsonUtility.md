# JsonUtility

JsonUtility resides within the `UnityEngine` namespace. It can be used to serialize objects into json and to deserialize json in objects.

Note that you can use JsonUtility in tandem with SimpleJSON.

[Pygments]: http://pygments.org/

### NpcResponse.cs
```c#
namespace Assets.Dialog.DataModels
{
    // This should match the structure of an element within the Json object 
    // dialog array.
    [Serializable]
    public class NpcResponse
    {
        public string Keyword;
        public string Response;
        public string Event;
    }
}
```