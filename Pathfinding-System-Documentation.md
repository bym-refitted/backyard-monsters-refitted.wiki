This document explains how the pathfinding system works in the original game at a technical level, based on decompiled code.

---

## Table of Contents
1. [The Costs Grid](#-the-_costs-grid)
2. [Coordinate Conversion](#-coordinate-conversion)
3. [Pathfinding Tasks](#-pathfinding-tasks)
4. [Finding the Path](#-finding-the-path)
5. [Line of Sight Checks](#%EF%B8%8F-line-of-sight-checks)
6. [Summary of Known or Flagged Issues](#-summary-of-known-or-flagged-issues)


<br>

# 📊 The `_costs` Grid

### Grid Initialization

The pathfinding system uses a **164×132 grid** where each cell is a `PATHINGobject` storing:
- X/Y coordinates
- Cost value
- Wall presence flag

**Key Details:**
- Stored as a 1D array representing a 2D grid
- Each cell indexed by key: `(x × 1000) + y`
- Default cost: **10** per cell

> ⚠️ **Known Issue:** The 164×132 grid is insufficient for fully upgraded yards. Buildings placed outside the grid bounds cause monsters to ignore walls and move straight to their target.

### Cost Assignment

Buildings contribute costs to grid cells through their `_gridCost` arrays, which define regions:

**Region Types:**
- **Outer region:** Lower cost (typically 10)
- **Inner region:** Higher cost (typically 200)

> _It is worth noting that while most buildings do have an "inner" and "outer" region, buildings can have any number of defined regions_

This encourages monsters to path around buildings rather than through them.

**Important:** Costs are **additive**, not overwritten. Overlapping regions accumulate their costs.

### Cost Calculation Example

**Visual Walkthrough:** To visualize what values `_costs` stores, imagine a section of a base with two sniper towers, a silo, and some wooden and stone blocks.

**Step 1: Default Costs**

Each space starts with a default cost of 10.

<img src="https://github.com/user-attachments/assets/72cde66b-406a-4c18-a751-37aa0d72cd19" alt="GridCosts1" width="600"/>

**Step 2: Adding Buildings (Sniper Tower & Silo)**

Both buildings have:
- Outer region: cost +10
- Inner region: cost +200

Since costs are **additive** and the inner/outer regions overlap:
- Inner region total: 10 (base) + 10 (outer) + 200 (inner) = **220**

<img src="https://github.com/user-attachments/assets/09bacd04-4fba-4684-b892-fcaa1fdc3373" alt="GridCosts2" width="600"/>

**Step 3: Adding Blocks**

| Block Type | Inner Cost | Outer Cost |
|------------|------------|------------|
| Wood Block (Lvl 1) | 100 (entire 2×2 area) | 20 (1 space beyond) |
| Stone Block (Lvl 2) | 200 (entire 2×2 area) | 20 (1 space beyond) |

- Inner cost formula: `100 + (100 × level)`
- Outer region extends **1 grid space** beyond the block's area

**Final Grid:**

<img src="https://github.com/user-attachments/assets/0b34fcba-e81c-4b78-8ea3-831e164f207f" alt="GridCosts3" width="600"/>

### Wall Registration

Only blocks/walls are registered to the grid via `PATHING.RegisterBuilding()`, despite the function name suggesting broader use. This function marks grid cells as containing walls.

### Grid Reset

The grid resets when `ResetCosts()` is called during:
- Base loading
- Wild monster attack start
- **Any building destruction during an attack**

---

<br>

# 🔄 Coordinate Conversion

### Coordinate Systems

The pathfinding system uses three coordinate systems:

| System | Description |
|--------|-------------|
| **Isometric** | Visual display coordinates |
| **Cartesian** | Internal game coordinates |
| **Grid** | `_costs` array coordinates |

### Conversion Functions

- `FromISO` / `ToISO`: Isometric ↔ Cartesian
- `GlobalLocal` / `LocalGlobal`: Cartesian ↔ Grid

### Cartesian to Grid Formula

```
Grid_X = floor((Cartesian_X / 10) + (grid_width / 2))
Grid_Y = floor((Cartesian_Y / 10) + (grid_height / 2))
```

> ⚠️ **Known Issue:** Buildings placed in increments of 5, but grid resolution is 10. Coordinates (125, 85) and (120, 80) map to the same grid cell, making the pathfinding grid **coarser than building placement**.

---

<br>

# 📋 Pathfinding Tasks

### Task Types

PATHING stores tasks in the `_floods` object with two task types:

#### 1. Flood Task (`PATHINGfloodobject`)
- One per unique **target coordinate**
- Stores flood-fill algorithm progress
- Contains multiple Path Tasks

#### 2. Path Task
- One per unique **starting coordinate** (per target)
- Stored in Flood Task's `startpoints` object
- No dedicated object type

### Example Structure

**Scenario:** 5 monsters attacking
- 1 monster: (5,5) → (20,30)
- 4 monsters: Various starts → (44,70)
  - 2 from (5,8)
  - 1 from (5,5)
  - 1 from (6,8)

**Resulting Tasks:**
```
_floods[20030].startpoint[5005]

_floods[44070].startpoint[5005]
_floods[44070].startpoint[5008]
_floods[44070].startpoint[6008]
```

### Callback Functions

Each Path Task contains callback functions (typically monster's `setWaypoints()`) to:
- Deliver the path when complete
- Handle grid resets (monster recalculates path)

> ⚠️ **Known Issue:** The code does **not check for duplicate callbacks** when adding them to Path Tasks.

### Target Selection

Monsters use `findTarget()` to choose initial targets:
- **Standard monsters:** Two closest buildings (screen distance, not pathfinding distance)
- **Special monsters:** Those preferring other monsters move straight to target

---

<br>

# 🔍 Finding the Path

### Flood Task Initialization

When initialized, a Flood Task creates two arrays:

| Array | Contents |
|-------|----------|
| **Fill** | All checked grid cells (including edges) |
| **Edge** | Current perimeter cells of filled area |

Each cell tracks its **depth** = total movement cost to reach it.

### Flood-Fill Algorithm

The algorithm expands outward from the target using these steps:

**For each edge cell with lowest depth:**
1. Check adjacent cells (8 directions)
2. For unchecked adjacent cells:
   - Add to both Fill and Edge arrays
   - Calculate depth: `current_depth + cell_cost × multiplier`
     - Diagonal: `1.5×` multiplier
     - Cardinal: `1.0×` multiplier
3. Remove current cell from Edge array

**Termination:** Algorithm continues until all Path Task starting points are reached.

### Algorithm Walkthrough

> **Note:** The cost values in these images differ slightly from the final `_costs` Grid section image (missing +20 to inner regions of silo/tower, and +30 to wall inner regions). The correct values are in the previous section. This doesn't change the resulting path.

**Initial State:** Target building cells added with depth = 0

<img src="https://github.com/user-attachments/assets/13496f79-3061-43d4-b5b4-9fe096a5cbd3" alt="Flood0" width="600"/>

> Technically every starting grid space is an edge, but inner cells with no unchecked adjacent spaces aren't marked as edges.

**Processing First Edge:** Top-right edge cell processes its adjacent cells
- Cardinal adjacent: depth = 0 + cost
- Diagonal adjacent: depth = 0 + (cost × 1.5)

<img src="https://github.com/user-attachments/assets/7e200755-1b44-4d42-8ea2-61f0a54bc44a" alt="Flood0_1" width="600"/>

**Processing All Initial Edges:** Calculated top-to-bottom, left-to-right

<img src="https://github.com/user-attachments/assets/f492f91e-732d-4939-8211-cb1be2fe5517" alt="Flood1" width="600"/>

> ⚠️ **Known Issue:** Many spaces have higher depths than expected. The algorithm won't re-add already-checked spaces. When diagonal cells are added first with 1.5× cost, cardinal neighbors can't provide a better path. Only corner edges calculate depths without the diagonal multiplier.

**Iteration with Depth 15 Edges:**

<img src="https://github.com/user-attachments/assets/4b4011ec-af8d-4474-977e-17cc1a93e4e8" alt="Flood2" width="600"/>

**Iteration with Depth 25 Edges:**

<img src="https://github.com/user-attachments/assets/174741ac-a41e-40e4-971c-3dfc12f10b17" alt="Flood3" width="600"/>

**Iterations with Depth 30 and 35 Edges:**

<img src="https://github.com/user-attachments/assets/858af357-2251-4d8e-8e5c-45f8c5213485" alt="Flood5" width="600"/>

**Iterations with Depth 40, 45, and 50 Edges:**

<img src="https://github.com/user-attachments/assets/f79011d9-4829-4352-8490-527a2e419e5a" alt="Flood8" width="600"/>

**Final Flood Area:** Algorithm reaches the monster's starting location

<img src="https://github.com/user-attachments/assets/36d6fc76-1a54-4204-9e4b-0d9359038d03" alt="FloodEnd" width="600"/>

If multiple starting locations exist, the algorithm continues until all are found.

### Special Cases

**Out-of-Bounds Start:**
- Starting point nudged toward target until within grid bounds

> ⚠️ **Known Issue:** Nudged start points can land inside walls at grid edges, forcing monsters to target the wall directly.

**Ignoring Walls:**
- Wall cells treated as cost = 20
- Separate Flood Tasks created for wall-ignoring monsters

### Path Reconstruction

Once the algorithm reaches a starting point:

1. Start from monster's starting cell
2. Check all adjacent cells
3. Move to cell with lowest depth
4. Repeat until depth = 0 (target reached)

**Final Path:**

<img src="https://github.com/user-attachments/assets/d04ef4c4-08de-4dd1-9805-6252c6572453" alt="Path" width="600"/>

**If path encounters a wall:**
- Wall becomes new target
- Path to wall is returned

### Random Movement

When a monster is on a cell with a depth of 20 or less they have a **60% chance** to:
- Move to random cell within 3-cell radius
- Only if random cell depth ≤ current depth

This causes monsters to spread across their target area.

---

<br>

# 👁️ Line of Sight Checks

PATHING includes a Line of Sight function (used outside pathfinding):

### Check Process

1. Calculate direction from monster to target
2. Advance in straight line toward target
3. Check each cell for walls
4. **Fail** if wall detected, **Pass** otherwise

### Building Transparency

- Function has parameter to toggle non-block building visibility
- **Currently unused** — only Blocks registered to grid
- Result: Monsters see through all non-block buildings

### Visual Example

Two monsters making Line of Sight checks to a sniper tower:
- **Northern monster:** Check fails due to block in the way
- **Eastern monster:** Check passes despite another sniper tower in the way

<img src="https://github.com/user-attachments/assets/894d4f46-4a30-4320-a238-f042b12025d2" alt="LineOfSight" width="600"/>

---

<br>

# 🚩 Summary of Known or Flagged Issues

| Issue | Impact |
|-------|--------|
| Grid too small (164×132) | Monsters ignore walls for oversized yards |
| Grid resolution coarser than placement | Multiple building positions map to same cell |
| No duplicate callback checking | Potential redundant function calls |
| Diagonal cost priority | Suboptimal paths with inflated costs |
| Out-of-bounds nudging into walls | Monsters target edge walls unnecessarily |

