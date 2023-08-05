## MenuPool

***
### _MenuPool is only use in releases before The Gary release v4_
In The Gary v4 the MenuPool is no longer required and was removed, menus can now be made visible when you require them, please refer to the latest examples.
***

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