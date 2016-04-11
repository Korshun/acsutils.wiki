Constants
---------

`int MAX_PLAYERS` - maximum amount of players in Zandronum multiplayer.

Engine information
------------------

### IsZandronum
`bool IsZandronum()`

Returns true if the mod is being played in Zandronum.

Examples:
	
	if (IsZandronum())
		// Use workaronds
	else
		// Use ZDoom 2.7.1 features
		
### IsOpenGL
`bool IsOpenGL()`

Returns true if the OpenGL renderer is being used, false if software.

### ScreenWidth
`int ScreenWidth()`

Returns the current video mode's horizontal resolution in pixels.

### ScreenHeight
`int ScreenHeight()`

Returns the current video mode's vertical resolution in pixels.

### AspectRatio
`fixed AspectRatio()`

Returns the aspect ratio of the current video mode **as a fixed-point number**.

Utilities
---------

### SetInventory
`void SetInventory(str item, int amount)`

Sets the amount of inventory items of type `item`
in activator's inventory to be equal to `amount`.

Examples:
	
	SetInventory("Shells", 8); // The player will now have exactly 8 shells.
	SetInventory("IsReloading", 0); // Set the "IsReloading" flag to 0.
	
### SetActorInventory
`void SetActorInventory(actor tid, str item, int amount)`

Sets the amount of inventory items in the given actor's inventory.

**Needs examples**

### ClearHudMessage
`void ClearHudMessage(hid id)`

Removes the hud message with the given id.

**Needs examples**

### ActorDistance
`fixed ActorDistance(actor tid1, actor tid2)`

Returns the distance between actors' positions.

### ActorDistance2D
`fixed ActorDistance2D(actor tid1, actor tid2)`

Returns the distance on the XY plane between actors' positions.

### PlayerName
`str PlayerName(player player)`

Returns the name of the specified player.

Examples:

	for (int i = 0; i < MAX_PLAYERS; i++)
	{
		print(s:"Player ", d:i, "'s name is ", s:PlayerName(i));
	}

### ActivatorName
`str ActivatorName()`

If the activator is not a player, returns his DECORATE actor name.

If the activator is a player, returns the player's name.

Examples:

	print(s:"Your name is ", s:ActivatorName());
	
	SetActivator(2); // Some monster.
	PrintBold(s:"This monster's type is ", s:ActivatorName());

### ActivatorIsPlayer
`bool ActivatorIsPlayer()`

Returns true if the activator is a player.

