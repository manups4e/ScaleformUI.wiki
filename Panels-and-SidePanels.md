Panels in ScaleformUI are available in 2 different types, classic panels, and side panels.  
Each panel is bound to an item, this means that if a panel is added to an item, it will be visible only if that item is selected.  
All panels are directly accessible only by the mouse cursor, but can be interacted with the controller or code via their methods / values.

## Panels
### UIMenuColorPanel
![image](https://user-images.githubusercontent.com/4005518/162625225-d415d474-7ed2-45f1-92e3-9a75f4acd00e.png)  
The first of the panels we are gonna see now is the Color panel.  
It comes in 3 different color templates: 
* Makeup colors (64 colors for make up palette)
* Hair colors (64 colors for hair palette)
* Custom colors (customizable number of colors decided by the developer)
It's called via:
C#:
```c#
UIMenuColorPanel(string title, ColorPanelType ColorType, int startIndex = 0) // for the predefined palettes
UIMenuColorPanel(string title, List<HudColor> colors, int startIndex = 0) // for the customizable colors
```
Lua:
```lua
UIMenuColorPanel.New(title, colorType, startIndex, colors) // colors is nil if using predefined palettes or a table of colors
```
Currently ScaleformUI supports only HUD colors, this means you can only set a custom palette by using a List<HudColors> in C# or a table of strings in Lua ad example: {"HUD_COLOUR_GREEN", "HUD_COLOUR_RED", "HUD_COLOUR_FREEMODE", "HUD_COLOUR_PURPLE", "HUD_COLOUR_TREVOR"}  
The color panel has only a couple more of features:
C#:
```c#
int CurrentSelection{ get; set; }
ColorPanelChangedEvent OnColorPanelChange(UIMenuItem parentItem, UIMenuColorPanel panel, int newValue)
```
Lua:
```lua
:CurrentSelection(new_value)
OnColorPanelChanged = function(item, panel, newindex)
```

***

### UIMenuPercentagePanel
![image](https://user-images.githubusercontent.com/4005518/162625751-100d9360-b0c3-4376-9657-729722298a05.png)
This panel is simply a progressive panel.  
Called via:
C#:
```c#
UIMenuPercentagePanel(string title, string MinText = "0%", string MaxText = "100%", float initialValue = 0)
```
Lua:
```lua
UIMenuPercentagePanel.New(title, minText, maxText, initialValue)
```

Its functions are:
C#:
```c#
float Percentage { get; set; }
PercentagePanelChangedEvent OnPercentagePanelChange(UIMenuItem item, UIMenuPercentagePanel panel, float value)
```
Lua:
```lua
:Percentage(value)
OnPercentagePanelChange = function(item, panel, value)
```

***

### UIMenuGridPanel
![image](https://user-images.githubusercontent.com/4005518/162626688-4af59182-8f4d-4798-922b-f1065da67f2d.png)  
* This scaleform comes 2 variants: full / horizontal.  
* It's value is a Vector2 in Lua and a PointF in C#, both X and Y go from 0 to 1 this means that a value of 0.5 is the center of the grid.

Called via:  
C#:
```c#
UIMenuGridPanel(string TopText, string LeftText, string RightText, string BottomText, PointF circlePosition) // full grid
UIMenuGridPanel(string LeftText, string RightText, PointF circlePosition) // half grid
```
Lua:
```lua
UIMenuGridPanel.New(topText, leftText, rightText, bottomText, circlePosition, gridType) -- set gridType to 0 for the full grid or 1 for the horizontal grid
```

Its functions are:  
C#:
```c#
PointF CirclePosition { get; set; }
GridPanelChangedEvent OnGridPanelChange(UIMenuItem item, UIMenuGridPanel panel, PointF newPosition)
```
Lua:
```lua
:CirclePosition(position)
OnGridPanelChanged = function(item, panel, newPosition) 
```
***
### UIMenuStatisticsPanel
![image](https://user-images.githubusercontent.com/4005518/162627026-10065394-a185-463b-a3d2-cdff6720a0bd.png)  
This panel is not interactable by user input, it will only show given infos.  
Called via:
C#:
```c#
UIMenuStatisticsPanel()
```
Lua:
```lua
UIMenuStatisticsPanel.New(items)
```

The panel is essentially a list of statistics, you can add them via:
C#:
```c#
panel.AddStatistics(string Name, float val)
```
Lua:
```lua
:AddStatistic(name, value)
```

The available functions for this panel are:  
C#:
```c#
AddStatistics(string Name, float val)
float GetPercentage(int ItemId)
SetPercentage(int ItemId, float number)
```
Lua:
```lua
:AddStatistic(name, value)
:GetPercentage(id) -- returns a statistic value
:UpdateStatistic(id, value) -- updates an existing statistic value
```
***
***

## Side Panels
Currently only 2 side panels are available.

### UIVehicleColourPickerPanel
![image](https://user-images.githubusercontent.com/4005518/162627553-770a84a0-7b60-469a-a5a2-88c991d3a5d8.png)  
Since the classic color panel is not enough to show all the vehicle colors available, i decided to make a new side panel only for them.  

you call it via:  
C#
```c#
public UIVehicleColourPickerPanel(PanelSide side, string title)
public UIVehicleColourPickerPanel(PanelSide side, string title, HudColor BgColor)
```
Lua
```lua
UIVehicleColorPickerPanel.New(side, title, color)
```
Its functions are:  
C#
```c#
string Title { get; set; }
VehicleColorPickerSelectEvent OnVehicleColorPickerSelect(UIMenuItem item, UIVehicleColourPickerPanel panel, int colorIndex)
```
Lua
```lua
:UpdatePanelTitle(title)
PickerSelect = function(item, panel, colorIndex)
```
***
### UIMissionDetailsPanel
![image](https://user-images.githubusercontent.com/4005518/162627871-fad1dac4-7055-4187-819c-e21dfd8d865f.png)  
Initialized via:  
```c#
public UIMissionDetailsPanel(PanelSide side, string title, bool inside, string txd = "", string txn = "")
public UIMissionDetailsPanel(PanelSide side, string title, HudColor color, string txd = "", string txn = "")
```
Lua:
```lua
UIMissionDetailsPanel.New(side, title, color, inside, txd, txn)
```

This panel is a bit more complex as it needs 1 more item to work, for each item in the side panel we must initialize a new `UIMenuFreemodeDetailsItem`:  
C#:
```c#
UIFreemodeDetailsItem(string textLeft, string textRight, bool separator)
UIFreemodeDetailsItem(string textLeft, string textRight, BadgeIcon icon, HudColor iconColor = HudColor.HUD_COLOUR_FREEMODE, bool tick = false)
```
Lua:
```lua
UIMenuFreemodeDetailsItem.New(textLeft, textRight, seperator, icon, iconColor, tick) -- if icon and iconColor are specified, then separator will be ignored, also icon is a Badge.. the same used for normal UIMenuItems
```

The panel's functions are:  
C#:
```c#
string Title { get; set; }
UpdatePanelPicture(string txd, string txn)
AddItem(UIFreemodeDetailsItem item)
RemoveItem(int idx)
```
Lua:
```lua
:UpdatePanelTitle(title)
:UpdatePanelPicture(txd, txn)
:AddItem(newitem)
:RemoveItemAt(index)
```