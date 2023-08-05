Each menu you'll make will have these items, they're one of the main part of the menu building, the user will interact with the items and the items will produce events in which you can respond based on user input.  
* If you're coding in LUA, when creating items, you can avoid setting the colors, they will be defaulted to the default menu color.  
* Also in the `:function(something)` functions, if you don't send anything in you'll get the value in return.  
Example:  
Lua:
```lua
item:RightLabel("hi i'm the right label") -- this will set the right label
local rightLabel = item:RightLabel() -- this will return the item's right label.
```
***

## UIMenuItem
![image](https://user-images.githubusercontent.com/4005518/162608037-bc6e4c8e-a912-4465-bc8b-cfccedf6948d.png)  

The Basic item, this is the one from which all other items come from, it can have a right label that can change based on needs.  
Note:  
To know what badges are available, check [Elements/Badge.lua](https://github.com/manups4e/ScaleformUI/blob/master/ScaleformUI_Lua/src/Elements/Badge.lua)!  
To know the colors available check https://docs.fivem.net/docs/game-references/hud-colors/  

Called via:
C#:
```c#
public UIMenuItem(string text);
public UIMenuItem(string text, string description);
public UIMenuItem(string text, uint descriptionHash);
public UIMenuItem(string text, string description, HudColor mainColor, HudColor highlightColor);
public UIMenuItem(string text, uint descriptionHash, HudColor mainColor, HudColor highlightColor);
public UIMenuItem(string text, string description, HudColor color, HudColor highlightColor, HudColor textColor, HudColor highlightedTextColor);
public UIMenuItem(string text, uint descriptionHash, HudColor color, HudColor highlightColor, HudColor textColor, HudColor highlightedTextColor);
```
Lua:
```lua
UIMenuItem.New(text, description, color, highlightColor, textColor, highlightedTextColor)
```
This menu is the one from which all other items inherit, this means that every other menu item has the same functions and features of this item except for some disabled ones for design reason.

C#:
```c#
HudColor MainColor { get; set; }
HudColor HighlightColor { get; set; }
HudColor TextColor { get; set; }
HudColor HighlightedTextColor { get; set; }
bool BlinkDescription { get; set; }
bool Selected { get; set; }
string Description { get; set; }
uint DescriptionHash { get; set; }
bool Enabled { get; set; }
string Label { get; set; }
SetLeftBadge(BadgeIcon badge)
BadgeIcon LeftBadge { get; }
SetRightBadge(BadgeIcon badge)
BadgeIcon RightBadge { get; }
SetRightLabel(string text)
string RightLabel { get; }
AddPanel(UIMenuPanel panel)
RemovePanelAt(int Index)
AddSidePanel(UIMenuSidePanel panel)
RemoveSidePanel()
UIMenu Parent { get; }
dynamic ItemData { get; set; }
ItemActivatedEvent Activated(UIMenu menu, UIMenuItem item)
```
Lua:
```lua
.ParentMenu
.RightBadge
.LeftBadge
:Selected(bool)
:Enabled(bool)
:Description(string)
:MainColor(color)
:TextColor(color)
:HighlightColor(color)
:HighlightedTextColor(color)
:Label(Text)
:RightLabel(Text)
:RightBadge(Badge)
:LeftBadge(Badge)
:AddPanel(Panel)
:RemovePanelAt(Index)
:AddSidePanel(sidePanel)
:BlinkDescription(bool)
Activated = function(menu)
```
***
## UIMenuListItem
![image](https://user-images.githubusercontent.com/4005518/162609041-3d969294-4208-47fa-887e-3a9c3fb6b34b.png)  
The second item you'll learn is the List item. In this you specify a list of items and the menu will scroll the items going left/right.  
This item has 2 events, `OnListChanged` called everytime the user goes left/right and `OnListSelected` called when the user press return on this item.  
The item inherits all the UIMenuItem functions and adds some of his.
Called with:  

C#:
```c#
UIMenuListItem(string text, List<dynamic> items, int index)
UIMenuListItem(string text, List<dynamic> items, int index, string description)
UIMenuListItem(string text, List<dynamic> items, int index, string description, HudColor mainColor, HudColor higlightColor)
UIMenuListItem(string text, List<dynamic> items, int index, string description, HudColor mainColor, HudColor higlightColor, HudColor textColor, HudColor highlightTextColor)
```
Lua:
```lua
UIMenuListItem.New(Text, Items, Index, Description, mainColor, highlightColor, textColor, highlightedTextColor)
```

Let's see what functions this item has besides the original ones and what functions are not available:  

C#:
```c#
int Index { get; set; }
List<object> Items { get; }
ChangeList(List<dynamic> list, int index)
SetRightBadge(BadgeIcon badge) // NOT AVAILABLE WILL THROW EXCEPTION
SetRightLabel(string text) // NOT AVAILABLE WILL THROW EXCEPTION
OnListChanged(UIMenuListItem item, int index)
OnListSelected(UIMenuListItem item, int index)
```
Lua:
```lua
.Items
:Index(Index)
:RightBadge() -- NOT AVAILABLE WILL PRINT AN ERROR
:RightLabel() -- NOT AVAILABLE WILL PRINT AN ERROR
:ChangeList(list)
OnListChanged = function(menu, item, newindex)
OnListSelected = function(menu, item, newindex)
```
***
## UIMenuDynamicListItem
![image](https://user-images.githubusercontent.com/4005518/162609798-658d1efa-1358-4f23-9747-1b3cee3c23fb.png)  
This is a dynamic version of the ListItem where you don't give a predefined list inside, but the right item selected is given on runtime (Very handy when positioning object for example or for very big lists where you can handle the right index by code and return the selected item here).  

Called with:  
C#:
```c#
UIMenuDynamicListItem(string text, string startingItem, DynamicListItemChangeCallback changeCallback)
UIMenuDynamicListItem(string text, string description, string startingItem, DynamicListItemChangeCallback changeCallback)
```
Lua:
```lua
UIMenuDynamicListItem.New(Text, Description, StartingString, callback, color, highlightColor, textColor, highlightedTextColor)
```
Starting item is the right item where you start.

Its functions are:  
C#:
```c#
delegate Task<string> DynamicListItemChangeCallback Callback(UIMenuDynamicListItem sender, ChangeDirection direction);
string CurrentListItem { get; set; }
```
Lua:
```lua
:CurrentListItem(item)
```

How do i use it? Pretty simple:  
C#:
```c#
float dynamicvalue = 0f;
dynamicItem = new UIMenuDynamicListItem("Dynamic List Item", "Try pressing ~INPUT_FRONTEND_LEFT~ or ~INPUT_FRONTEND_RIGHT~", dynamicvalue.ToString("F3"), async (sender, direction) =>
{
	if (direction == UIMenuDynamicListItem.ChangeDirection.Left) dynamicvalue -= 0.01f;
	else dynamicvalue += 0.01f;
	return dynamicvalue.ToString("F3");
});
```
Lua:
```lua
local dynamicValue = 0
local dynamicListItem = UIMenuDynamicListItem.New("Dynamic List Item", "Try pressing ~INPUT_FRONTEND_LEFT~ or ~INPUT_FRONTEND_RIGHT~", tostring(dynamicValue), function(item, direction)
	if(direction == "left") then
		dynamicValue = dynamicValue -1
	elseif(direction == "right") then
		dynamicValue = dynamicValue +1
	end
	return tostring(dynamicValue)
end)
```
Explanation: being this item very dynamic the callback you set when declaring it is the basic function called everytime you press left or right.  
After pressing left or right, something happens and a new value is returned to the item that will set it as its right label, pretty handy when you don't know what will come out. Let the game do it for you!!

***
## UIMenuCheckboxItem
![image](https://user-images.githubusercontent.com/4005518/162609521-a5a1f24a-9caf-4f6e-91c2-04e1916557aa.png)  
This item is basically a switch, returns true / false

Called via:  

C#:
```c#
UIMenuCheckboxItem(string text, bool check)
UIMenuCheckboxItem(string text, bool check, string description)
UIMenuCheckboxItem(string text, UIMenuCheckboxStyle style, bool check, string description)
UIMenuCheckboxItem(string text, UIMenuCheckboxStyle style, bool check, string description, HudColor mainColor, HudColor highlightColor)
```
Lua:
```lua
UIMenuCheckboxItem.New(Text, Check, checkStyle, Description, color, highlightColor, textColor, highlightedTextColor)
```

This item works simply by pressing return onto it or selecting it with your mouse, it will change its state.  
The only event this item has is `CheckboxEvent` called when you change its state.

Functions available:  
C#:
```c#
UIMenuCheckboxStyle Style { get; }
bool Checked { get; set; }
CheckboxEvent(UIMenuCheckboxItem item, bool newState)
```
Lua:
```lua
.CheckBoxStyle
:Checked(bool)
.OnCheckboxChanged = function(menu, item, checked)
```

***
## UIMenuSliderItem
![image](https://user-images.githubusercontent.com/4005518/162610316-5d6decde-bc5b-46ea-925f-5b8c18b2f918.png)  
A slider, a section of a progress item that slides in a predefined space.
* It comes with Mom and Dad icons too, simply set Heritage value to true!  
* This item works with int values, if you want to work with floating points you can convert its value.  
* You can specify the slider color.  

Called via:  
C#:
```c#
UIMenuSliderItem(string text)
UIMenuSliderItem(string text, string description)
UIMenuSliderItem(string text, string description, bool heritage)
UIMenuSliderItem(string text, string description, int max, int mult, int startVal, bool heritage)HudColor.HUD_COLOUR_FREEMODE, heritage)
UIMenuSliderItem(string text, string description, int max, int mult, int startVal, HudColor sliderColor, bool heritage = false)
```
Lua:
```lua
function UIMenuSliderItem.New(Text, Max, Multiplier, Index, Heritage, Description, sliderColor, color, highlightColor, textColor, highlightedTextColor)
```

Its functions are:  
C#:
```c#
HudColor SliderColor { get; set; }
ItemSliderEvent OnSliderChanged(UIMenuSliderItem item, int newIndex)
int Value { get; set; }
```
Lua:
```lua
:SliderColor(color)
:Index(Index)
.OnSliderChanged = function(menu, item, newindex)
.OnSliderSelected = function(menu, item, newindex)
```
***
## UIMenuProgressItem
![image](https://user-images.githubusercontent.com/4005518/162610832-fca01c29-e27e-46ed-97bb-36dca8d50991.png)  

This item is the same identical tween of UIMenuSliderItem with the only difference that the colored bar doesn't move but increases or decreases in side.
The only difference with the slider is that the event called when it gets changed is `OnProgressChanged` in C# and in Lua

***
## UIMenuStatsItem
![image](https://user-images.githubusercontent.com/4005518/162611147-6ad025a7-f018-44b9-909f-f7f2996cf016.png)  
This item behaves like the UIMenuProgressItem so it's pretty basic how it works.

***
## UIMenuSeparatorItem
![image](https://user-images.githubusercontent.com/4005518/162611905-89fdd3fc-6c14-4d74-b3ba-83320437d2b4.png)  
The separator. An item many people asked me, you can decide if it's ignored or selectable.
It has no functions and no events as it's only a separator.

Called via:
C#:
```c#
UIMenuSeparatorItem(string title, bool jumpable)
```
Lua:
```lua
UIMenuSeperatorItem.New(Text, jumpable , mainColor, highlightColor, textColor, highlightedTextColor)
```

