# PersistToJson.cs

SimpleJSON is located here: http://wiki.unity3d.com/index.php/SimpleJSON

To use SimpleJSON in Unity you just have to copy the SimpleJSON.cs file into your projects `Plugins` folder inside your assets folder.

## Relevant Project Files

* Assets/JsonLoader.cs
* Assets/Plugins/SimpleJSON.cs
* Assets/Resources/Babe.json


## JsonLoader.cs


This simple code file demonstrates loading a .json file (Babe.json) from the Resources folder and parsing it with the help of SimpleJSON.cs. Specifically, a couple of properties for an in-game npc are fetched along with her dialog response to a specified keyword.

[Pygments]: http://pygments.org/


```
using SimpleJSON;
using System.IO;
using UnityEngine;
using System.Linq;

public class JsonLoader : MonoBehaviour
{
    const string PATH = "Assets/Resources/Babe.json";

    private JSONObject npcJsonObject;

    private void Start()
    {
        string jsonString = File.ReadAllText(PATH);
        npcJsonObject = (JSONObject)JSON.Parse(jsonString);
        var babe = npcJsonObject["Babe"];

        Debug.Log("Name: " + babe["Name"]);
        Debug.Log("Sex: " + babe["Sex"]);

        var babeDialogResponses = babe["DialogResponses"];

        var babeGreeting = babeDialogResponses.Children.FirstOrDefault(child => child["Keyword"] == "greeting");
        Debug.Log("babeGreeting: " + babeGreeting["Response"].Value);
    }
}

```


The simple code above outputs the following to Unity's Console:

```
Name: Babe Anderson
Sex: Female
babeGreeting: Well hello, handsome.
```


## Babe.json

```
{
	"Babe": 
	{
		"Name": "Babe Anderson",
		"Sex": "Female",
		"DialogResponses": [
			{
				"Keyword": "greeting",
				"Response": "Well hello, handsome.",
				"Event":  "None"
			},
			{
				"Keyword": "name",
				"Response": "My name is Babe.",
				"Event":  "None"
			},
			{
				"Keyword": "job",
				"Response": "I'm an escort, honey.",
				"Event":  "None"
			},
			{
				"Keyword": "date",
				"Response": "Aren't you a little young?",
				"Event":  "None"
			},
			{
				"Keyword": "love",
				"Response": "Thank you. Though I doubt you really mean it.",
				"Event": "PlayerStatChange,Love,1"
			},
			{
				"Keyword": "",
				"Response": "Somethin' you wanna tell me, sugar?",
				"Event":  "None"
			},
			{
				"Keyword": "*",
				"Response": "What?",
				"Event":  "None"
			}
		]
	}
}

```