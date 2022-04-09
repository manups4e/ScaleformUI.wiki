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

