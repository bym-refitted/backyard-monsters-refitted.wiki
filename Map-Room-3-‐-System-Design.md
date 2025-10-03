# Map Room System Documentation

## Overview

The Map Room system (also known as World Map) is responsible for managing the game's world map, which consists of a grid of cells. The system uses a sophisticated chunk-loading mechanism to efficiently load and display only the portions of the map that players need at any given time.

## Map Versions

The game supports three different Map Room versions:

- **V1**: Legacy version
- **V2**: Zone-based loading system
- **V3**: Modern cell-based system with improved performance

Map version is controlled via `MapRoomVersion` enum and `CURRENT_MAPROOM_VERSION` setting.

## Map Dimensions

The world map is configured with the following dimensions (see `MapRoom` enum):

- **Width**: 800 cells
- **Height**: 800 cells
- **Max Players**: 2,500
- **Total Cells**: 640,000 cells (800 × 800)

## Architecture

### Client-Side Components

#### MapRoom3Data (`client/scripts/com/monsters/maproom3/data/MapRoom3Data.as`)

The core data management class that handles all cell loading and caching logic.

**Key Constants:**
- `CELL_LOAD_BUFFER_X = 30`: Horizontal buffer for cell loading
- `CELL_LOAD_BUFFER_Y = 30`: Vertical buffer for cell loading
- `MAX_CELLS_TO_REQUEST = 500`: Maximum cells per server request
- `DEFAULT_CELL_EXPIRY_TIME = 120000ms` (2 minutes): Cache time for normal cells
- `PLAYER_CELL_EXPIRY_TIME = 30000ms` (30 seconds): Cache time for player-owned cells
- `CELL_CREATION_LOOP_TIMEOUT = 25ms`: Time limit per frame for cell creation

**Key Properties:**
- `m_MapRoom3Cells`: Vector storing all 640,000 cell objects
- `m_PlayerOwnedCells`: Vector of cells owned by the current player
- `m_BorderCell`: Special cell used for out-of-bounds references
- `m_ExpiryTimeByCellId`: Dictionary tracking when cached cell data expires
- `m_PendingCellDataRequest`: Prevents multiple simultaneous server requests

#### MapRoom3Cell (`client/scripts/com/monsters/maproom3/MapRoom3Cell.as`)

Represents an individual cell on the map with properties like:
- Cell coordinates (x, y)
- Cell type (player base, empty, tribe, etc.)
- Height/terrain data
- Owner information
- Attack range and relationships

#### MapRoom3Window

The visual display window for the map, handling rendering and user interaction.

### Server-Side Components

#### Routes (`server/src/app.routes.ts`)

- `GET /worldmapv3/initworldmap`: Initial player cell data
- `POST /worldmapv3/getcells`: Batch cell data retrieval
- `POST /worldmapv3/relocate`: Base relocation
- `GET /worldmapv3/setmapversion`: Set map version

#### Controllers

- `initialPlayerCellData.ts`: Returns data for player's owned cells
- `getCells.ts`: Returns data for requested cell IDs
- `getNewMap.ts`: Returns map configuration

## Map Loading Process

### 1. Initialization Phase

When the map is first loaded:

```
MapRoom3.Setup()
  ├─> LoadInitialCellData(centerPoint)
  │   ├─> Request player cells via /initworldmap
  │   └─> Request cells in buffer area around center point
  └─> UpdateCellCreation() (spreads over multiple frames)
```

**Cell Creation Process:**
- All 640,000 cells are pre-allocated in memory as empty objects
- Cells are created incrementally over multiple frames (25ms per frame max)
- This prevents UI freezing during initialization
- Each cell starts with basic terrain data (height, type)

### 2. Initial Data Loading

**Step 1: Player Cell Data**
- `OnInitialPlayerCellDataLoaded()` fetches player's owned cells
- These are high-priority and loaded first
- Includes player's home base and any outposts

**Step 2: Initial Buffer Area**
- Calculates a rectangular area around the center point:
  - X range: `[centerX - 30, centerX + 30]`
  - Y range: `[centerY - 30, centerY + 30]`
- Requests cell data for approximately 3,600 cells (61 × 61 area)
- Cells are sent to server as cell IDs via `/getcells` endpoint

### 3. Dynamic Chunk Loading (Spiral Pattern)

The most sophisticated part of the system is the dynamic loading algorithm in `UpdateCellLoading()`.

#### Spiral Loading Algorithm

Instead of loading rectangular chunks, the system uses a **spiral pattern** radiating outward from the player's current view:

```
Starting point: (centerX, centerY)
Max iterations: CELL_LOAD_BUFFER_X * CELL_LOAD_BUFFER_Y * 4 = 3,600

Spiral pattern:
  5  4  3
  6  1  2
  7  8  9
```

**Algorithm Details:**
```actionscript
// Spiral variables
var dx:int = 0;      // X offset from center
var dy:int = 0;      // Y offset from center
var dirX:int = 0;    // X direction (-1, 0, or 1)
var dirY:int = -1;   // Y direction (starts moving up)

// For each position in the spiral
for (i = 0; i < maxIterations; i++) {
    currentX = centerX + dx;
    currentY = centerY + dy;
    
    // Change direction when hitting spiral corners
    if (dx == dy || (dx < 0 && dx == -dy) || (dx > 0 && dx == 1 - dy)) {
        // Rotate direction 90 degrees clockwise
        temp = dirX;
        dirX = -dirY;
        dirY = temp;
    }
    
    // Move to next position
    dx += dirX;
    dy += dirY;
    
    // Check if cell needs loading
    if (cellNeedsLoading(currentX, currentY)) {
        requestCells.push(cellID);
    }
    
    // Stop if we hit max cells per request
    if (requestCells.length >= 500) break;
}
```

**Why Spiral Loading?**
- Prioritizes cells closest to player's view
- Ensures smooth scrolling experience
- More efficient than loading rectangular chunks
- Better cache locality

### 4. Cell Caching and Expiry

**Cache Management:**
- Each loaded cell is timestamped with an expiry time
- `m_ExpiryTimeByCellId` dictionary tracks cell freshness
- Cells are marked with `-1` when pending load (prevents duplicate requests)

**Expiry Times:**
- **Normal cells**: 2 minutes (120,000ms)
- **Player cells**: 30 seconds (30,000ms) - more frequently updated
- **Bookmarked cells**: Loaded on demand, follow normal expiry

**Cell States:**
```
null: Never loaded
-1: Loading in progress
timestamp: Loaded, expires at this time
```

### 5. Request Throttling

**Prevents Server Overload:**
- Only ONE pending request at a time (`m_PendingCellDataRequest`)
- Max 500 cells per request (`MAX_CELLS_TO_REQUEST`)
- Subsequent load requests wait until current request completes

**Request Flow:**
```
UpdateCellLoading() called
  ├─> Check if request already pending -> Exit if true
  ├─> Build spiral list of cells to request
  ├─> Filter out already-loaded/pending cells
  ├─> Cap at 500 cells maximum
  ├─> Send request to server
  └─> Set pending flag
```

### 6. Bookmark Loading

Players can bookmark cells for quick access:

```
LoadBookmarkedCells(bookmarks)
  ├─> For each bookmark
  │   ├─> Check if cell data is expired
  │   └─> Add to request list if needed
  ├─> Cap at 500 cells
  └─> Request via /getcells endpoint
```

## Cell Data Format

### Client Request Format

**GET /initworldmap:**
```json
{
  "worldid": 0  // Optional, for debug/multi-world
}
```

**POST /getcells:**
```json
{
  "cellids": "[cellID1, cellID2, ...]",  // JSON-encoded array
  "worldid": 0  // Optional
}
```

**Cell ID Calculation:**
```javascript
cellID = cellY * mapWidth + cellX + 1
// Example: Cell at (10, 15) = 15 * 800 + 10 + 1 = 12,011
```

### Server Response Format

```json
{
  "error": 0,
  "celldata": [
    {
      // Player cell example
      "uid": 12345,              // User ID
      "b": 1,                    // Cell type (EnumYardType.PLAYER)
      "bid": 67890,              // Base ID
      "n": "PlayerName",         // Name
      "x": 100,                  // X coordinate
      "y": 200,                  // Y coordinate
      "l": 45,                   // Level
      "pl": 1000,                // Protection level
      "r": 0,                    // Resources flag
      "rel": 0,                  // Relationship (friend, enemy, etc.)
      "lo": 0,                   // Locked status
      "fr": 0,                   // Flinger in range
      "p": 0,                    // Protected
      "d": 0,                    // Destroyed
      "t": 0                     // Time
    },
    {
      // Terrain/resource cell example
      "i": 80,                   // Item ID (bush, rock, etc.)
      "x": 101,
      "y": 201
    }
  ],
  "alliancedata": [             // Optional alliance info
    {
      "alliance_id": 5,
      "name": "The Warriors",
      "tag": "WAR"
    }
  ]
}
```

## Performance Optimizations

### 1. Chunked Cell Creation
- Spreads 640,000 cell allocation over multiple frames
- 25ms timeout per frame prevents UI freezing
- Maintains 60 FPS during initialization

### 2. Smart Caching
- 2-minute cache for static cells
- 30-second cache for dynamic player cells
- Reduces server requests by ~90%

### 3. Request Batching
- Batches up to 500 cells per request
- Reduces HTTP overhead
- Minimizes server round-trips

### 4. Lazy Loading
- Only loads cells when needed
- Spiral pattern prioritizes visible area
- Background cells load opportunistically

### 5. Memory Management
- Pre-allocated cell vector (no dynamic resizing)
- Cells reuse objects instead of creating new ones
- Dictionary for fast cell lookup by ID

## Common Operations

### Finding a Cell
```actionscript
// Get cell at coordinates (x, y)
cell = MapRoom3Data.GetMapRoom3Cell(x, y);

// Returns BorderCell if out of bounds
if (cell.cellType == EnumYardType.BORDER) {
    // Cell is outside map boundaries
}
```

### Calculating Cell Range
```actionscript
// Get all cells within hexagonal range
cells = GetHexCellsInRange(centerCell, range);

// Used for:
// - Attack range calculations
// - Stronghold influence areas
// - Visual effects
```

### Refreshing Cell Data
```actionscript
// Force reload of specific cells
LoadBookmarkedCells(bookmarks);

// Or by coordinates
LoadCell(x, y, forceLoad = true);
```

## Debugging

### Debug Flags
- `MapRoom3Data.DEBUG_WORLD_ID`: Force specific world ID for testing
- Set to non-zero to override world selection

### Logging
- Cell load requests logged with timing data
- Cache hit/miss statistics available
- Spiral pattern visualization possible

## Related Files

**Client (ActionScript 3):**
- `client/scripts/com/monsters/maproom3/MapRoom3.as`
- `client/scripts/com/monsters/maproom3/MapRoom3Cell.as`
- `client/scripts/com/monsters/maproom3/data/MapRoom3Data.as`
- `client/scripts/com/monsters/maproom3/MapRoom3Window.as`
- `client/scripts/com/monsters/maproom_manager/MapRoomManager.as`

**Server (TypeScript):**
- `server/src/controllers/maproom/v3/getCells.ts`
- `server/src/controllers/maproom/v3/initialPlayerCellData.ts`
- `server/src/controllers/maproom/getNewMap.ts`
- `server/src/enums/MapRoom.ts`
- `server/src/enums/EnumYardType.ts`

**Routes:**
- `server/src/app.routes.ts` (lines 333-370)
