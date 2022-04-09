## Requirements  
* Grand Theft Auto V  
* FiveM  
* Visual Studio or FxDK for C#   
* ScaleformUI  

## How to install ScaleformUI  

### Streaming the Scaleforms.
FiveM and streamed scaleforms are a strange match, if you would place the streamed gfxs along with your resource and restart it.. weird things happen!!  
So to avoid bad things, i prepared a zip called ScaleformUI_Assets containing a ready to start empty script to stream your scaleforms separated from any script at all. This way even if you restart your script 100 times, the scaleforms won't go 🍌🍌🍌.  
Simply unzip ScaleformUI_Assets and place the resource wherever you want in your resources folder and start it before you start any other ScaleformUI dependant script.

### C# 
1. Download the latest release of ScaleformUI_Csharp, unzip it and place it in your resources folder.
2. It contains the ScaleformUI library and ExamleMenu script. If you want to use the library directly, simply take ScaleformUI.dll and delete the rest.
3. Add ScaleformUI.dll to your references in your Visual Studio /FxDK project and in your script's folder specifying it in the resource manifest's `files {}` section.

### Lua
1. Download the latest release of ScaleformUI_Lua, unzip it and place it in your resources folder.
2. It contains the ScaleformUI.lua file, the 💖 of your API and example.lua. If you don't want the example menu, simply delete the file and remove it from the manifest.
3. Remember to start the ScaleformUI script after you started the Assets to ensure the scaleforms are loaded correctly on client joining!

## How to use it?  
### C#
Simply use the reference in the project and on compilation it should copy the dll in the output folder along with your client.net.dll, copy the dll if you didn't do that before and add the reference in the resource's manifest `files {}` section, you're good to go!🍾🥂🎉

### Lua
There are 2 ways you can use the ScaleformUI.lua library.
1. First option: Place your ScaleformUI.lua in each resource that uses it and start it before any other client file.
2. Second option: Leave it in its own ScaleformUI resource and start it before the other resources. When you want to use it in any resource simply add `"@ScaleformUI/ScaleformUI.lua",` in the resource manifest in the client_scripts section before anything else.  

I personally suggest the **second option** for 2 main reasons: the first is that whenever you need to update the API you do it only once in its own resource, the second reason is that this way you don't risk to have multiple instances of the API at the same time for each script.. less memory used, happy players, happy scripter, happy me! 🥳🥳

---

**Now for the fun part.**
## How do i make a menu?
### C#
### Lua