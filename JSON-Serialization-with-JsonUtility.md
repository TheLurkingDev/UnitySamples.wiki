# JsonUtility



[Pygments]: http://pygments.org/

## Using JsonUtility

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