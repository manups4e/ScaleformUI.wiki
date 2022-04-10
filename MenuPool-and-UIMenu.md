## MenuPool
MenuPool is the main container.. everything you do is inside this.  
Each menu and pause menu is contained here, it handles the menu processes and can handle the menus.
Let's see the main functions of this container!  

First of all it must be instantiated in every script you have one or more menus.
so at the beginning of your script you'll write:  
C#:
```c#
public MenuPool MenuPool = new MenuPool();
```
Lua:
```lua
MenuPool = MenuPool.New()
```

Now, what can you do with this pool?  
We must handle all the menus so first of all we'll write the code to control and draw the menus per frame.  
C#:
```c#
// in constructor.
Tick += MenuHandling;

// in your code.
public async Task MenuHandling()
{
    MenuPool.ProcessMenus();
}
```
Lua:
```lua
-- to handle controls and inputs to the menu
Citizen.CreateThread(function()
    while true do
        Wait(0)
        pool:ProcessControl()
    end
end)

-- to draw the menu... since the controls await response from the Scaleform..
-- drawing in the same thread of the controls would lead to a blinking menu everytime a control is pressed and awaited in response.
Citizen.CreateThread(function()
    while true do
        Wait(0)
        MenuPool:Draw()
    end
end)
```
**Why do i need 2 threads in Lua and only one in C#?**
The difference is this.. C# admits multithreading on a different level than Lua that.. well.. it's lua.. sadly the only way multithreading is possible in lua is by declaring 2 threads manually.
Every script that needs to handle menus in `Lua` and has a MenuPool in it, needs 2 threads to run concurrently.  
One is the Controls processing of the MenuPool, the other is the Drawing process, they need to be separated as the controls processing awaits responses from the scaleforms, if the drawing is run with it, while it waits the drawing would pause making the menu disappear / blink / lag. 

## I'm handling the menus, how do create one?  
Everytime we create a new menu we need to add it to the pool to let it handle the menu for us.  

C#
```c#
UIMenu mainMenu = new UIMenu("Banner Title", "SUBTITLE", new PointF(0, 0));
MenuPool.Add(mainMenu);
```
Lua:
```lua
local mainMenu = UIMenu.New("Banner Title", "SUBTITLE", 0, 0)
MenuPool:Add(mainMenu)
```
This is just the beginning, now let's see what else the MenuPool can be used for!
MenuPool can be used for these functions:  
C#:
```c#
Add(UIMenu menu)
Add(TabView pauseMenu)
AddSubMenu(UIMenu menu, string text)
AddSubMenu(UIMenu menu, string text, PointF offset)
AddSubMenu(UIMenu menu, string text, string description) // the most used as usually all submenus inherit the parentMenu properties.
AddSubMenu(UIMenu menu, string text, string description, PointF offset)
ProcessMenus()
CloseAllMenus()
bool IsAnyMenuOpen
bool IsAnyPauseMenuOpen
```
Lua:
```lua
:AddSubMenu(Menu, Text, Description, KeepPosition, KeepBanner)
:Add(Menu)
:AddPauseMenu(Menu)
:ProcessControl()
:Draw()
:CloseAllMenus()
:IsAnyMenuOpen() // return bool
:IsAnyPauseMenuOpen() // return bool
```
## UIMenu
![image](https://user-images.githubusercontent.com/4005518/162590980-a84456c2-5aee-4481-a3f3-3626752f74ce.png)  
The base of each menu.  
UIMenu contains the banner, title, subtitle, descriptions, a list of items and windows, the events when anything happens is handled by the menu itself.  
It controls everything.. 👀  
**How do we create a UIMenu?**  
It is created like this:  
C#:
```c#
public UIMenu(string title, string subtitle, bool glare = false, bool alternativeTitle = false)
public UIMenu(string title, string subtitle, PointF offset, bool glare = false, bool alternativeTitle = false)
public UIMenu(string title, string subtitle, PointF offset, KeyValuePair<string, string> customBanner, bool glare = false, bool alternativeTitle = false)
public UIMenu(string title, string subtitle, PointF offset, string spriteLibrary, string spriteName, bool glare = false, bool alternativeTitle = false)
```
Lua:
```lua
UIMenu.New(Title, Subtitle, X, Y, glare, txtDictionary, txtName, alternativeTitle)
```

What can i do with it?  
These are some of the main things you can do with it:  
C#:
```c#
bool MouseControlsEnabled // true to use mouse / false to dic
bool EnableAnimation // enable / disable the scrolling animation
MenuAnimationType AnimationType // what scrolling animation you want it to do?
bool MouseWheelControlEnabled
int MaxItemsOnScreen // the number of item to see on the screen before the scrolling kicks in.
AddItem(UIMenuItem item) // adds an item to the menu
RemoveItemAt(int index) // removes an item by its index
RemoveItem(UIMenuItem item) // removes an item
AddWindow(UIMenuWindow window) // Adds a windows to the menu
RemoveWindowAt(int index) // removes the window at index
GoUp() // makes the menu go up by 1 item
GoDown() // makes the menu go down by 1 item
GoLeft() // if the item supports it, it makes the item index go left once
GoRight() // if the item supports it, it makes the item index go right once
Select(bool playSound) // the same as pressing return on your keyboard
GoBack() // the same as pressing backspace on your keyboard
bool Visible // this activate the menu and makes it visible on screen, it can return if the menu is visible or not
int CurrentSelection // sets or returns the current selection in menu
bool IsUsingController // returns true if you're using the controller
IndexChangedEvent OnIndexChange(UIMenu sender, int newIndex) // this is called everytime you go up or down in the menu
ItemSelectEvent OnItemSelect(UIMenu sender, UIMenuItem selectedItem, int index) // called when a UIMenuItem is selected
CheckboxChangeEvent OnCheckboxChange(UIMenu sender, UIMenuCheckboxItem checkboxItem, bool Checked) // called when a UIMenuCheckBoxItem is changed true or false
ListChangedEvent OnListChange(UIMenu sender, UIMenuListItem listItem, int newIndex)  // called when a UIMenuListItem is changed left or right
ListSelectedEvent OnListSelect(UIMenu sender, UIMenuListItem listItem, int newIndex) // called when a UIMenuListItem is selected
SliderChangedEvent OnSliderChange(UIMenu sender, UIMenuSliderItem listItem, int newIndex) // called when a UIMenuSliderItem is changed left or right
OnProgressChanged OnProgressChange(UIMenu menu, UIMenuProgressItem item, int newIndex) // called when a UIMenuProgressItem is changed left or right
OnProgressSelected OnProgressSelect(UIMenu menu, UIMenuProgressItem item, int newIndex) // called when a UIMenuProgressItem is selected
StatItemProgressChange OnStatsItemChanged(UIMenu menu, UIMenuStatsItem item, int value) // called when a UIMenuStatsItem is changed left or right
ColorPanelChangedEvent OnColorPanelChange(UIMenuItem menu, UIMenuColorPanel panel, int index) // called when a UIMenuColorPanel is interacted with
PercentagePanelChangedEvent OnPercentagePanelChange(UIMenuItem menu, UIMenuPercentagePanel panel, float value) // called when a UIMenuPercentagePanel is interacted with
GridPanelChangedEvent OnGridPanelChange(UIMenuItem menu, UIMenuGridPanel panel, PointF value) // called when a UIMenuGridPanel is interacted with
MenuStateChangeEvent OnMenuStateChanged(UIMenu oldMenu, UIMenu newMenu, MenuState state) // called when a the menu is opened, closed, changed to a submenu, or gone back to a parent menu
```
Lua:

```lua
:MaxItemsOnScreen(max) -- the number of item to see on the screen before the scrolling kicks in.
:AnimationEnabled(enable) -- enable / disable the scrolling animation
:AnimationType(animType) -- what scrolling animation you want it to do?
:CurrentSelection(value) -- sets or returns the current selection in menu
:AddWindow(Window) -- Adds a windows to the menu
:RemoveWindowAt(Index) -- removes the window at index
:AddItem(Item) -- adds an item to the menu
:RemoveItemAt(Index) -- removes an item by its index
:RemoveItem(item) -- removes an item
:Visible(bool) -- this activate the menu and makes it visible on screen, it can return if the menu is visible or not
:GoUp() -- makes the menu go up by 1 item
:GoDown() -- makes the menu go down by 1 item
:GoLeft() -- if the item supports it, it makes the item index go left once
:GoRight() -- if the item supports it, it makes the item index go right once
:SelectItem(play) -- the same as pressing return on your keyboard
:GoBack() -- the same as pressing backspace on your keyboard
:AddInstructionButton(button) -- adds an instructional button to the current menu
:RemoveInstructionButton(button) -- removes an instructional button to the current menu
OnIndexChange = function(menu, newindex) -- this is called everytime you go up or down in the menu
OnListChange = function(menu, list, newindex) -- called when a UIMenuListItem is changed left or right
OnSliderChange = function(menu, slider, newindex) -- called when a UIMenuSliderItem is changed left or right
OnProgressChange = function(menu, progress, newindex) -- called when a UIMenuProgressItem is changed left or right
OnCheckboxChange = function(menu, item, checked) -- called when a UIMenuCheckBoxItem is changed true or false
OnListSelect = function(menu, list, index) -- called when a UIMenuListItem is selected
OnSliderSelect = function(menu, slider, index) -- called when a UIMenuSliderItem is selected
OnProgressSelect = function(menu, progress, index) -- called when a UIMenuProgressItem is selected
OnItemSelect = function(menu, item, index) -- called when a UIMenuItem is selected
OnMenuChanged = function(oldmenu, newmenu, change) -- called when a the menu is opened, closed, changed to a submenu, or gone back to a parent menu
OnColorPanelChanged = function(oldmenu, newmenu, change) -- called when a UIMenuColorPanel is interacted with
OnPercentagePanelChanged = function(oldmenu, newmenu, change) -- called when a UIMenuPercentagePanel is interacted with
OnGridPanelChanged = function(oldmenu, newmenu, change) -- called when a UIMenuGridPanel is interacted with
```
Note that this are some of the UIMenu function working atm and they can be changed / added / removed in any moment due to development needs!

## Description
![image](https://user-images.githubusercontent.com/4005518/162612416-63b1a6f8-e74f-4ed6-8ac2-39c5b0cadd46.png)  
The menu will show a description for each item that has one, the description is bounded to the selected item and will change when you select a different item.  
It supports emojis, blips, and input icons.

