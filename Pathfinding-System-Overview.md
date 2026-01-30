# Pathfinding System Functionality:
This page explains and documents how the pathfinding system worked in the original game, at a technical level, based on the decompiled code available to us.

## `_costs` Grid
The game uses a grid-based system to give directions on where monsters should move, and to determine how costly it is to move to particular locations.

**Setting up the Grid.** Once PATHING's `Setup` function is called, it initializes a 164x132 grid where each grid space is a `PATHINGobject` that stores its x/y coordinates, its cost, and whether or not a wall is in that space.
- This 164x132 grid is held in the `_costs` object.
- `_costs` is a 1d array storing a 2d grid, so each grid space is given a key based on their (x,y) coordinates. This key is equal to (x*1000 + y).
- Each grid space is given a "cost" value of 10 by default.

> **Notable flaw:**
> The 164x132 grid size is not large enough for a base that has all of its yard expansion upgrades. Players with these large yards can place buildings outside of the grid's bounds.
> Monsters ignore all walls and simply move straight to their target if it is out of bounds.

**Setup Costs.** To give each grid space their proper cost, PATHING grabs every building in the base and calls `Cost` using that building. How costly it is to move through a building is determined by that building object's `_gridCost` array.
A building's `_gridCost` array is a 2d array that is meant to contain one or more "regions" in or around the building. For example, the Twig Snapper has two regions: one "outer" region that contains its entire 7x7 area that has a cost of 10, and an "inner" region that takes up a 5x5 area in the building's center which has a cost of 200. Most buildings have an "outer" region with a lower cost and an "inner" region with a very high cost. This is so monsters will path around a building's edges rather than go straight through them.

**Visual Walkthrough.** To visualize what values `_costs` is storing, imagine a section of a base that appears like this: with two sniper towers, a silo, and some wooden and stone blocks. Each one of these grid spaces will be given a cost.
Each space by default has a cost of 10, so a 10 will be placed onto each grid space to denote its cost.

<img width="962" height="961" alt="GridCosts1" src="https://github.com/user-attachments/assets/72cde66b-406a-4c18-a751-37aa0d72cd19" />

The costs of the Sniper Tower and the Silo will be added next. Both of these buildings have an "outer" region with a cost of 10, and an "inner" region with a cost of 200.

The cost value of a grid space is always added to, not overwritten. Because the "inner" and "outer regions of the Sniper and Silo overlap, their "inner" region will actually have a cost of 210, which is also added to the default cost of 10.
Now the `_costs` Grid looks as follows:

<img width="1010" height="1007" alt="GridCosts2" src="https://github.com/user-attachments/assets/09bacd04-4fba-4684-b892-fcaa1fdc3373" />

Now the cost of the wood and stone blocks need to be added. Blocks also have two regions:
- Their inner region has a base cost of 100, increasing by 100 per level of the block. In this case, the wooden block's cost is 100, and the stone block's cost is 200. *This region covers the block's entire 2x2 area*.
- A block's outer region has a cost of 20, and is not affected by the block's level. This outer region *extends 1 space beyond the block's in-game area*. This makes any grid space within 1 space of a block is more expensive to move through. This also makes grid spaces near multiple blocks even more expensive.
Once the costs for the blocks are added, the `_costs` grid is essentially complete:

<img width="1018" height="1016" alt="GridCosts3" src="https://github.com/user-attachments/assets/0b34fcba-e81c-4b78-8ea3-831e164f207f" />

**Walls.** The only thing that's left is to insert which grid spaces have a wall. Every time a block is loaded or placed/moved, it calls `PATHING.RegisterBuilding` and gives the block's region as the parameters. This function is responsible for giving the grid spaces their "has a wall" state.
Despite the function name `RegisterBuilding` implying it's used for many kinds of buildings, it is only ever used with walls/blocks.

**Resetting the Grid.** Each game tick, PATHING checks whether the grid's "cost" values need to be reset. This is true whenever the `ResetCosts` function is called. `ResetCosts` is called whenever loading a base, when a wild monster attack begins, and *whenever a building is destroyed during an attack*.

<br>

## Converting Building Coordinates to Grid Coordinates
PATHING has functions to convert coordinates between their isometric, Cartesian, and `_costs` grid values.
- `FromISO` and `ToISO` convert isometric coordinates to Cartesian coordinates and vice versa.
- `GlobalLocal` and `LocalGlobal` convert cartesian coordinates to `_costs` grid coordinates and vice versa.
- `_costs` grid coordinates are always integers.

To convert from Cartesian coordinates to the Grid's coordinate system:
- Divide the Cartesian coordinates X and Y values by 10.
- Add half the grid's width to X, and half the grid's height to Y.
- Convert the X and Y values to an integer.

> **Notable flaw:**
> Building locations are placed in increments of 5 in the game. But, whether you place a building at Cartesian coordinates (x125, y85), or at (x120, y80)... the building will still be placed on the same `_costs` grid space because the coordinates are divided by 10 then turned into an integer.
> In other words, the pathfinding grid's resolution is *coarser* than it is for building placement.

<br>

## Pathfinding Tasks
**Task Types.** PATHING contains all of its current "Pathfinding Tasks" in its `_floods` object. There are two kinds of tasks, which I will call a *Flood Task* and a *Path Task*.
- *Flood Tasks* are represented as `PATHINGfloodobject`s in the code. There is a *Flood Task* stored in `_floods` for every target coordinate that a monster is trying to get to. The `PATHINGfloodobject` is used to store the progress of the Flood Fill algorithm the pathfinding system uses to find the path.
- *Path Tasks* do not have any special named object that represents them. There is a *Path Task* stored in the *Flood Task* for every starting coordinate that a monster is in. In the code, the `PATHINGfloodobject` stores all of these *Path Tasks* in its `startpoints` object.

For example, say there are 5 monsters:
- One monster is trying to get to the grid coordinates (x20,y30), and is starting from grid coordinates (x5,y5).
- The other four monsters are trying to get to grid coordinates (x44,y70). Two are starting from grid coordinates (x5,y8), one is starting from (x5,y5), and the last one is starting from (x6,y8).

In this case, there will be two *Flood Tasks* stored in `_floods`, one with the key "20030" for coordinates (x20,y30), and the other with the key "44070" for (44,y77).
- The *Flood Task* for coordinates (x20,y30) will only have 1 *Path Task* since there is only one monster moving to these coordinates. The task has key "5005".
- The *Flood Task* for coordinates (x44,y70) will have 3 *Path Tasks* since there are 3 starting locations across the 4 monsters. The tasks have the keys "5008", "5005", and "6008".

> all objects in `_floods` in this case:
> `_floods[20030].startpoint[5005]`
> `_floods[44070].startpoint[5005]`, `_floods[44070].startpoints[5008]`, `_floods[44070].startpoint[6008]`

**Callback Functions.** Each *Path Task* is given a list of callback functions to call when the *Path Task* is finished or the `_costs` grid is reset. In this case, the callback function is always the monster's `setWaypoints` function. This is so that if multiple monsters are moving to the same target, from the same starting location, all of the monsters get the path at once.
If the callback function is called due to the `_costs` grid being reset, the monster stays where they are and calls their `findTarget` function again. In practical terms, this means whenever a building is destroyed in an attack, each monster that was waiting for a path has to restart the pathfinding process from the beginning.

> Notable flaw:
> When adding a monster's callback function to a *Path Task*, the code **does not check for duplicates**.

**Choosing a Target.** Attacking monsters choose their initial target via their `findTarget` function. Monsters typically find the two closest buildings to target (closest literally on the screen, nothing pathfinding related is used to determine what's closest). The only exception is monsters that prefer targeting other monsters, which simply just move straight to their target monster.

<br>

## Finding the Path
**Completing a Flood Task.** When a *Flood Task* is initialized, it takes every grid space the target area encompasses and adds it all to a "fill" array and an "edge" array.
- The "fill" array contains every grid space that the task has checked (includes edge spaces).
- The "edge" array contains every grid space that is at the edge of the fill area. It is practically like the "outline" of the fill area.
- Each grid space in the arrays have a "depth" that represents the *total* cost to move to that space.

**The Flood-Fill Algorithm** is used to determine the path monsters should take to get to their target. What this algorithm does is essentially:
- For every "edge" grid space with the current lowest depth (aka lowest total cost):
	- For each adjacent grid space that has not been checked already:
		- Add the adjacent grid space to the "fill" array and the "edge" array.
		- Give the adjacent grid space a depth equal to the current edge space's depth, plus the adjacent grid space's cost in `_costs` (Multiplied by 1.5x if diagonal).
	- Remove self from the edge array

The *Flood Task*'s algorithm continues until it reaches the starting location for every single *Path Task* it has.

**Visual Walkthrough.** To visualize the Flood Fill algorithm, assume a monster wants to navigate to a Sniper Tower, and sends a *Flood Task* for PATHING to complete. First the algorithm initializes each "fill" and "edge" space with every grid space the sniper tower encompasses. Each one of these spaces is initialized with a depth of 0.

> The cost values in these images differ from the final image in the `_costs` Grid section. The values in that section are the correct ones. When I was making the images for this section, I forgot to add 20 to the "inner region" of the silo, and sniper tower, and forgot to add 30 to the "inner region" of the walls. This mistake does not change the resulting path, however.

<img width="1280" height="977" alt="Flood0" src="https://github.com/user-attachments/assets/13496f79-3061-43d4-b5b4-9fe096a5cbd3" />

> Technically, every starting grid space counts as an edge. However, since the inner region doesn't have any adjacent grid spaces that aren't already contained in the "fill" space, I have not marked them as edges.

I'll handle just a single edge first. Say the top-right edge space is handled. Each adjacent grid space around this one will get added as an edge. Each one of these spaces will have a depth equal to the depth of the current space (which is 0), plus the cost of that adjacent space. When traveling diagonally, the adjacent space's cost is multiplied by 1.5x.

<img width="1245" height="947" alt="Flood0_1" src="https://github.com/user-attachments/assets/7e200755-1b44-4d42-8ea2-61f0a54bc44a" />

Every edge space needs to handled. I will be calculating this from top-to-bottom, left-to-right. Each edge space gets their adjacent spaces added as edges with their respective depth

<img width="1299" height="986" alt="Flood1" src="https://github.com/user-attachments/assets/f492f91e-732d-4939-8211-cb1be2fe5517" />

> **Notable flaw:**
> Notice how many spaces have a depth that is higher than expected. This is because the algorithm will not add an edge space for any space that has already been checked. When a diagonal adjacent space is added, it gets added with the 1.5x cost, even if there is another edge space that is both adjacent and not diagonal to it. 
> Because I calculated this from top-to-bottom, left-to-right, only the corner edges were able to calculate depths without a 1.5x cost multiplier.

Next, we need to keep track of the edge space with the lowest depth. In this case, the lowest depth of any edge space is 15. 
This means the algorithm will always process the least expensive paths first.
Here's the next iteration:

<img width="1293" height="989" alt="Flood2" src="https://github.com/user-attachments/assets/4b4011ec-af8d-4474-977e-17cc1a93e4e8" />

Now the edge space with the lowest depth is 25. Those edges are calculated next:

<img width="1293" height="984" alt="Flood3" src="https://github.com/user-attachments/assets/174741ac-a41e-40e4-971c-3dfc12f10b17" />

I'll calculate the next two iterations, the depths 30 and 35 edges.

<img width="1289" height="983" alt="Flood5" src="https://github.com/user-attachments/assets/858af357-2251-4d8e-8e5c-45f8c5213485" />

Then edges for depths 40, 45, and 50...

<img width="1221" height="928" alt="Flood8" src="https://github.com/user-attachments/assets/f79011d9-4829-4352-8490-527a2e419e5a" />

The algorithm continues expanding the fill area until, eventually, it reaches the monster's starting location:

<img width="1281" height="978" alt="FloodEnd" src="https://github.com/user-attachments/assets/36d6fc76-1a54-4204-9e4b-0d9359038d03" />

If there were multiple starting locations that must be found, then the algorithm would continue until all of them are found.

*Starting Out-of-Bounds.* When the monster's starting position is out-of-bounds of the `_costs` grid, the starting point is nudged forward towards the monster's target until the start point is within the grid's bounds again.

> **Notable flaw:**
> When the monster's start point is nudged back in bounds, the start point can be placed directly into a wall. When this happens, the monster has no valid paths that don't go through the wall. So, if a wall happens to be on the edge of the `_costs` grid, a monster can sometimes target the block directly despite seemingly not needing to.

**Completing a Path Task.** Once the Flood Fill algorithm reaches a starting point, the shortest path to the monster's target must be recreated. The process for doing this is fairly straightforward:
- Starting from the monster's starting space...
- Check each adjacent space for the one with the lowest depth
	- repeat until a space with depth 0 is reached.
	
In the end, the final path appears as follows:

<img width="1243" height="947" alt="Path" src="https://github.com/user-attachments/assets/d04ef4c4-08de-4dd1-9805-6252c6572453" />

**If a Path Encounters a Wall,** then the wall becomes the monster's new target and the path to the wall is given to the monster.

**If a Monster Ignores Walls,** then any grid space containing a wall is treated as having a grid cost of "20" during the "flood fill" algorithm step. *Flood Tasks* that ignore walls are separated from the ones that don't ignore walls, even if the target locations are the same.

**Random Movement.** When a monster is very close to its target, it has a 60% for it to move to a random grid space within 3 spaces, as long as that random grid space does not have a higher depth. This makes it so monsters spread out across their target if they can.

<br>

## Line of Sight Checks
While PATHING does not do any Line of Sight checks in its Pathfinding algorithm, it does contain the function for doing such checks. In order to check if a monster has a Line of Sight to their target: it first finds the direction towards the target, then starts advancing towards the target in a straight line starting from the monster's position. The space is checked for a wall each time it advances. If it sees a wall, then the check naturally fails.

There is a parameter in the Line of Sight function that enables/disables the ability for monsters to see through other buildings that aren't Blocks. Since Blocks are the only buildings that are ever registered to the grid, this parameter goes unused. Currently, monsters can perfectly see through every other building in the yard.

Here is a visualization of the Line of Sight check. Two monsters are making a Line of Sight check to a sniper tower. The northern monster's check fails due to a block in the way, while the eastern monster's check passes even with another sniper tower in the way.

<img width="1315" height="927" alt="LineOfSight" src="https://github.com/user-attachments/assets/894d4f46-4a30-4320-a238-f042b12025d2" />