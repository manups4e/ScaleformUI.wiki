These are all the Scaleforms that ScaleformUI handles for you, providing a user friendly API for you to implement in your scritps!
***
## BigMessage
![image](https://user-images.githubusercontent.com/4005518/162581479-ccb4dabe-9225-4e9a-9b20-69fb5f7f0c15.png)
***
the Big Message feature is located in  
C#:  
```c#
ScaleformUI.BigMessageInstance
```  
Lua:  
```lua
ScaleformUI.Scaleforms.BigMessageInstance
```

Methods available for C#:  
```c#
ShowMissionPassedMessage(string msg, int time = 5000)  
ShowColoredShard(string msg, string desc, HudColor textColor, HudColor bgColor, int time = 5000)  
ShowOldMessage(string msg, int time = 5000)  
ShowSimpleShard(string title, string subtitle, int time = 5000)  
ShowRankupMessage(string msg, string subtitle, int rank, int time = 5000)  
ShowWeaponPurchasedMessage(string bigMessage, string weaponName, WeaponHash weapon, int time = 5000)  
ShowMpMessageLarge(string msg, int time = 5000)  
ShowMpWastedMessage(string msg, string sub, int time = 5000)
ShowCustomShard(string funcName, params object[] paremeters)  
```

Functions available for Lua (Note: if time is not specified, it will be fixed at 5000):  
```lua
ShowMissionPassedMessage(msg, time)
ShowColoredShard(msg, desc, textColor, bgColor, time)
ShowOldMessage(msg, time)
ShowSimpleShard(msg, subtitle, time)
ShowRankupMessage(msg, subtitle, rank, time)
ShowWeaponPurchasedMessage(bigMessage, weaponName, weaponHash, time)
ShowMpMessageLarge(msg, time)
ShowMpWastedMessage(msg, subtitle, time)
```
***
## MediumMessage
![image](https://user-images.githubusercontent.com/4005518/162582501-cd80a049-21ff-477e-b567-84b8fb477188.png)

Located in:  
C#:  
```c#
ScaleformUI.MedMessageInstance
```

Lua:
```lua
ScaleformUI.Scaleforms.MidMessageInstance
```

At the moment this scaleform consists of only 1 function  
C#:
```c#
ShowColoredShard(string msg, string desc, HudColor bgColor, bool useDarkerShard = false, bool useCondensedShard = false, int time = 5000)
```

Lua (Note: if the time is not declared it will be dafaulted to 5000):
```lua
ShowColoredShard(msg, desc, textColor, useDarkerShard, useCondensedShard, time)
```
***
## InstructionalButtons
![image](https://user-images.githubusercontent.com/4005518/162583983-be7a6a7d-c976-4258-9aea-c5e03d15c514.png)

The instructional buttons are used to guide the player while using the menus but they can be used for whatever reason (one of them is the saving notification). It's located in:  
C#:
```c#
ScaleformUI.InstructionalButtons
```
Lua:
```lua
ScaleformUI.Scaleforms.InstructionalButtons
```

Before showing what and how this scaleform performs, we need to look at one more component to make it work, an `InstructionalButton` must be declared for each control the developer wants to add or remove.

the InstructionalButton can be created in a list in c# or in a table in lua and then the list/table can be added via the instructionalButtons's SetInstructionalButtons function.

here's an example:  
C#:
```c#
// new InstructionalButton(Control control, string text, PadCheck padFilter = PadCheck.Any)
// new InstructionalButton(List<Control> controls, string text, PadCheck padFilter = PadCheck.Any)
// new InstructionalButton(Control gamepadControl, Control keyboardControl, string text)
// InstructionalButton(List<Control> gamepadControls, List<Control> keyboardControls, string text)
// InstructionalButton(InputGroup control, string text, PadCheck padFilter = PadCheck.Any)

List<InstructionalButton> buttons = new List<InstructionalButton>()
{
	new InstructionalButton(Control.PhoneCancel, Game.GetGXTEntry("HUD_INPUT3")),
	new InstructionalButton(Control.LookUpDown, "Scroll text", PadCheck.Controller),
	new InstructionalButton(InputGroup.INPUTGROUP_CURSOR_SCROLL, "Scroll text", PadCheck.Keyboard)
	// cannot make difference between controller / keyboard here in 1 line because we are using the InputGroup for keyboard
};
ScaleformUI.InstructionalButtons.SetInstructionalButtons(buttons);

```
Lua:
```lua
-- InstructionalButton.New(text, padcheck, gamepadControls, keyboardControls, inputGroup)

-- padCheck can be -1 for both, 0 for gamepad, 1 for keyboard and mouse, it filters to show that control only for the selected control or both
-- gamepadControls can be one or a table of controls, for example 51 or {51, 47, 176, 177}
-- keyboardControls the same as gamepadControls,
-- inpuGroup can be set to handle all the buttons needed automatically (needs gamepad and keyboard controls to be -1)

local buttons = {
	InstructionalButton.New(GetLabelText("HUD_INPUT3"), -1, 177, 177, -1),
	InstructionalButton.New("Scroll text", 0, 2, -1, -1),
	InstructionalButton.New("Scroll text", 1, -1, -1, "INPUTGROUP_CURSOR_SCROLL")
	-- cannot make difference between controller / keyboard here in 1 line because we are using the InputGroup for keyboard
}
ScaleformUI.Scaleforms.InstructionalButtons:SetInstructionalButtons(buttons)
```
The InstructionalButton can be filtered, setting 1 or more controls for controller / keyboard separately and can handle InputGroups, using the padcheck the control selected will be shown only if the player is using one of the 2 input methods.

Back to the Instructional Buttons let's see what this baby can do:  
C#:
```c#
IsSaving // used to check if the saving notification is showing (the one with the rotating circle)
SetInstructionalButtons(List<InstructionalButton> buttons)
RemoveInstructionalButtons(List<InstructionalButton> buttons)
AddInstructionalButton(InstructionalButton button)
RemoveInstructionalButton(InstructionalButton button)
RemoveInstructionalButton(int button)
ClearButtonList()
AddSavingText(LoadingSpinnerType spinnerType, string text, int time)
```
Lua:
```lua
.IsSaving // used to check if the saving notification is showing (the one with the rotating circle)
SetInstructionalButtons(buttons)
AddInstructionalButton(button)
RemoveInstructionalButton(button)
ClearButtonList()
ShowBusySpinner(spinnerType, text, time)
```
***
## PopupWarning
![image](https://user-images.githubusercontent.com/4005518/162582803-87963fe6-7ea2-4ef4-896a-65a579f755b3.png)

The Warning screen is a customizable screen that can be updated on the go and is compatible with instructionalButtons to make the user decide the action he/she/they wants to make.

It is located in:  
C#:  
```c#
ScaleformUI.Warning
```
Lua:
```lua
ScaleformUI.Scaleforms.Warning
```
Its functions consist of:  
C#
```c#
ShowWarning(string title, string subtitle, string prompt = "", string errorMsg = "", WarningPopupType type = WarningPopupType.Classic)
ShowWarningWithButtons(string title, string subtitle, string prompt, List<InstructionalButton> buttons, string errorMsg = "", WarningPopupType type = WarningPopupType.Classic)
UpdateWarning(string title, string subtitle, string prompt = "", string errorMsg = "", WarningPopupType type = WarningPopupType.Classic)
Dispose() // used to stop showing the Warning
OnButtonPressed (InstructionalButton button) // this is an event called if one of the instructional buttons available are pressed while the warning is showing
```
Lua:
```lua
ShowWarning(title, subtitle, prompt, errorMsg, warningType)
ShowWarningWithButtons(title, subtitle, prompt, buttons, errorMsg, warningType)
UpdateWarning(title, subtitle, prompt, errorMsg, warningType)
Dispose() -- used to stop showing the Warning
OnButtonPressed = function(button) end -- function called if one of the instructional buttons available are pressed while the warning is showing
```
***
## MinimapOverlays
![image](https://github.com/manups4e/ScaleformUI/assets/4005518/3f1dbc73-da73-4c8c-813e-cae8c92f96d8)

Let's add as many overlays (textures) as you want to the ingame Map and Minimap, useful for custom maps!

It is located in:  
C#:  
```c#
ScaleformUI.MinimapOverlays
```
Lua:
```lua
ScaleformUI.Scaleforms.MinimapOverlays
```
Its functions consist of:  
C#:
```c#
static async Task<int> AddOverlayToMinimap(string textureDict, string textureName, float x, float y, float width = -1, float height = -1, int alpha = -1, bool centered = false) // values set to -1 are ignored, if centered is false, texture pivot center will be on its Top-Left corner
void RemoveOverlayFromMinimap(int overlayId) // removes the selected overlay from the minimap
```
Lua:
```lua
:AddOverlayToMinimap(textureDict, textureName, x, y, width, height, alpha, centered) --  values set to -1 are ignored, if centered is false texture pivot center will be on its Top-Left corner
-- [x, y, width, height are floats, values cannot be integers!], [textureDict, textureName, x, y MUST BE GIVEN]
:RemoveOverlayFromMinimap(overlayId) -- removes the selected overlay from the minimap
```
***
## BigFeed
![image](https://github.com/manups4e/ScaleformUI/assets/4005518/62bc56a8-c67d-43f6-9c6a-2511b23a7c04)

the Big Feed feature is located in  
C#:  
```c#
ScaleformUI.BigFeed
```  
Lua:  
```lua
ScaleformUI.Scaleforms.BigFeed
```

Methods available for C#:  
```c#
bool RightAligned // Decides if the feed is centered or right aligned, *MUST* be called before Enabled
bool DisabledNotifications // If true disables all kind of notifications while the feed is showing
string Title // Sets the title of the BigFeedInstance
string Subtitle // Sets the subtitle of the BigFeedInstance
string BodyText // Sets the body text of the BigFeedInstance
string TextureDictionary // The Texture Dictionary (TXD) where the texture is loaded
string TextureName // The texture in the dictionary
bool Enabled // Toggles the BigFeedInstance on or off
void UpdatePicture(string txd, string txn) // updates the texture
```

Functions available for Lua (Note: if time is not specified, it will be fixed at 5000):  
```lua
:Title(title) -- Sets the title of the BigFeedInstance, if no title is provided it will return the current title
:Subtitle(subtitle) -- Sets the subtitle of the BigFeedInstance, if no subtitle is provided it will return the current subtitle
:BodyText(body) -- Sets the body text of the BigFeedInstance, if no body text is provided it will return the current body text
:RightAligned(rightAligned) -- [boolean] Sets the BigFeedInstance to be right aligned, if no state is provided it will return the current state
:Texture(textureName, textureDictionary) -- Sets the texture of the BigFeedInstance, if no texture is provided it will return the current texture
:Enabled(enabled) -- [boolean] Toggles the BigFeedInstance on or off, if a state is not provided it will return the current enabled state
```
***
## Countdown
https://github.com/manups4e/ScaleformUI/assets/4005518/acb4e55c-88b8-4159-b522-e3767f5c2892

the Countdown feature is located in  
C#:  
```c#
ScaleformUI.Countdown
```  
Lua:  
```lua
ScaleformUI.Scaleforms.Countdown
```

Methods available for C#:
```c#
async Task Start(int number = 3, HudColor hudColor = HudColor.HUD_COLOUR_GREEN, string countdownAudioName = "321", string countdownAudioRef = "Car_Club_Races_Pursuit_Series_Sounds", string goAudioName = "Go", string goAudioRef = "Car_Club_Races_Pursuit_Series_Sounds")
// This will start a countdown and play the audio for each step, default is 3, 2, 1, GO
// method is awaitable and will return when the countdown shows "GO"
```

Lua
```lua
:Start(number, hudColour, countdownAudioName, countdownAudioRef, goAudioName, goAudioRef)
---Starts the countdown
---@param number number? - The number to start the countdown from
---@param hudColour number? - The hud colour to use for the countdown
---@param countdownAudioName string? - The audio name to play for each number
---@param countdownAudioRef string? - The audio ref to play for each number
---@param goAudioName string? - The audio name to play when the countdown is finished
---@param goAudioRef string? - The audio ref to play when the countdown is finished
---@return promise
-- consider that:
  if number == nil then number = 3 end
  if hudColour == nil then hudColour = 18 end
  if countdownAudioName == nil then countdownAudioName = "321" end
  if countdownAudioRef == nil then countdownAudioRef = "Car_Club_Races_Pursuit_Series_Sounds" end
  if goAudioName == nil then goAudioName = "Go" end
  if goAudioRef == nil then goAudioRef = "Car_Club_Races_Pursuit_Series_Sounds" end

```


