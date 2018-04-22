# JsonUtility

JsonUtility resides within the `UnityEngine` namespace. It can be used to serialize objects into json and to deserialize json in objects.

Note that you can use JsonUtility in tandem with SimpleJSON.


## Creating a Class To Use With JsonUtility

For a class to be used with JsonUtility, it must be marked as `[Serializable]`.

Also, its members cannot contain public properties. You must instead use public fields.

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

## Using JsonUtility With SimpleJSON

The following class utilizes SimpleJSON to parse a json string read from a file. It also uses JsonUtility to deserialize the json into an NpcResponse object.

### JsonDialog.cs

### NpcResponse.cs
```c#
using Assets.Dialog.DataModels;
using SimpleJSON;
using System.IO;
using System.Linq;
using UnityEngine;

public class JsonDialog
{
    public JsonDialog(string npcName)
    {
        LoadDialogForNpc(npcName);
    }

    private string basePath = "Assets/Resources/";
    private string fileExtension = ".json";

    private JSONNode npcDialogNode;
    private JSONNode npcDialogResponses;

    public NpcResponse GetNpcResponse(string key)
    {        
        var responseObject = npcDialogResponses.Children.FirstOrDefault(child => child["Keyword"] == key);
                
        var stringResponse = responseObject.ToString();
        NpcResponse response = JsonUtility.FromJson<NpcResponse>(stringResponse);
        return response;
    }

    private void LoadDialogForNpc(string npcName)
    {
        string jsonString = File.ReadAllText(basePath + npcName + fileExtension);
        JSONObject npcJsonObject = (JSONObject)JSON.Parse(jsonString);
        npcDialogNode = npcJsonObject[npcName];
        npcDialogResponses = npcDialogNode["DialogResponses"];
    }
}

```