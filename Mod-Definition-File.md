The mod definition file tells the Icepick important information about your mod, such as it's name, what it does, and how to load your mod files into the game. The mod definition file needs to be added if you are going to upload your mod to Titanfall Mods.

## mod.json

The mod definition is a json file that sits in the root directory of your mod. It will tell the Icepick what your mod is, what it does, how to contact you, and any custom files you want to include. 

To create it, simply create a plain text file in your mods directory and rename it to `mod.json`. eg. `data/mods/MyName.MyCoolMod/mod.json`

## Keys

These are the available keys to use for your mod.json file to change how it is loaded.

|Key|Description|Required|
|---|-----------|--------|
|ApiId|Your unique mod identifier, used to check for updates with the TitanfallMods server.|Yes|
|Name|Sets the name of your mod in the Icepick launcher.|Yes|
|Description|Sets the subtitle of mod in the Icepick launcher.|Yes|
|Authors|An array of strings detailing who made the mod.|No|
|Contacts|An array of strings detailing who to contact about the mod.|No|
|Version|A string of what version the mod is. Used primarily for the mod developer themselves.|No|
|CustomScripts|An array of CustomScript objects which tell the TTF2SDK how to load your scripts.|Yes if you have new script files|

## CustomScripts

The Icepick can load custom scripts into the game if you do not simply want to replace an existing one. These must be added to the `CustomScripts` array of your mod.json file.  

Each custom script must be a new json object in the array.

|Key|Description|Required|
|---|-----------|--------|
|Path|Path to the script file to load, relative to your mods path.|Yes|
|RunOn|An rson string of which contexts to run the script in. eg. `CLIENT || SERVER` (Client or Server)|Yes|
|ClientCallback|The name of the function to load if loading on the Client context. eg. `Toolgun_Client_Init`|If RunOn specifies CLIENT|
|ServerCallback|The name of the function to load if loading on the Server context. eg. `Toolgun_Server_Init`|If RunOn specifies SERVER|

## Example

```
{
	"ApiId" : "QYvjkbc2tjhkPdisn",
	"Name" : "Example Mod",
	"Description" : "This example mod will load a custom file.",
	"Authors" : [
		"James Wilkinson"
	],
	"Contacts" : [
		"titanfall@jameswilko.com"
	],
	"Version" : "0.1",
	"CustomScripts": [
		{
			"Path": "scripts/cl_my_custom_file.nut",
			"RunOn": "CLIENT",
			"ClientCallback": "MyClientInitFunction"
		},
		{
			"Path": "scripts/sv_my_server_file.nut",
			"RunOn": "SERVER",
			"ServerCallback": "MyServerInitFunction"
		},
		{
			"Path": "scripts/sh_my_shared_file.nut",
			"RunOn": "SERVER || CLIENT",
			"ClientCallback": "ExampleMod_Cl_Init",
			"ServerCallback": "ExampleMod_Sv_Init"
		}
	]
}
```