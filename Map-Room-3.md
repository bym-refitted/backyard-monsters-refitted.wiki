# 🌍 MapRoom3 Tile Set Altitude Ranges

This document outlines the altitude (`min_alt` to `max_alt`) ranges in which each tile image appears in the **MapRoom3** world. Tiles are grouped by theme, and ranges are inclusive of `min_alt` and exclusive of `max_alt`.

---

## 🟢 Default Tile Set

### 🌿 Clover Tiles (Low Altitude Vegetation)
| Tile # | Image Path                            | Altitude Range  |
|--------|----------------------------------------|-----------------|
| 1      | `worldmap/tiles/clover01.png`         | 32 ≤ h < 35     |
| 2      | `worldmap/tiles/clover02.png`         | 35 ≤ h < 38     |
| 3      | `worldmap/tiles/clover03.png`         | 38 ≤ h < 41     |
| 4      | `worldmap/tiles/clover04.png`         | 41 ≤ h < 44     |
| 5      | `worldmap/tiles/clover05.png`         | 44 ≤ h < 47     |
| 6      | `worldmap/tiles/clover06.png`         | 47 ≤ h < 50     |

---

### 🍂 Brown Plant Tiles (Dry Mid-Altitude Vegetation)
| Tile # | Image Path                            | Altitude Range  |
|--------|----------------------------------------|-----------------|
| 7      | `worldmap/tiles/brownplant01.png`     | 50 ≤ h < 52     |
| 8      | `worldmap/tiles/brownplant02.png`     | 52 ≤ h < 54     |
| 9      | `worldmap/tiles/brownplant03.png`     | 54 ≤ h < 56     |
| 10     | `worldmap/tiles/brownplant04.png`     | 56 ≤ h < 58     |
| 11     | `worldmap/tiles/brownplant05.png`     | 58 ≤ h < 60     |

---

### 🌱 Green Plant Tiles (Lush Vegetation)
| Tile # | Image Path                            | Altitude Range  |
|--------|----------------------------------------|-----------------|
| 12     | `worldmap/tiles/greenplant01.png`     | 60 ≤ h < 62     |
| 13     | `worldmap/tiles/greenplant02.png`     | 62 ≤ h < 64     |
| 14     | `worldmap/tiles/greenplant03.png`     | 64 ≤ h < 66     |
| 15     | `worldmap/tiles/greenplant04.png`     | 66 ≤ h < 68     |
| 16     | `worldmap/tiles/greenplant05.png`     | 68 ≤ h < 70     |

---

### 🌵 Spiky Plant Tiles (Rough Terrain)
| Tile # | Image Path                            | Altitude Range  |
|--------|----------------------------------------|-----------------|
| 17     | `worldmap/tiles/spiky01.png`          | 70 ≤ h < 71     |
| 18     | `worldmap/tiles/spiky02.png`          | 71 ≤ h < 72     |
| 19     | `worldmap/tiles/spiky03.png`          | 72 ≤ h < 73     |
| 20     | `worldmap/tiles/spiky04.png`          | 73 ≤ h < 75     |
| 21     | `worldmap/tiles/spiky05.png`          | 75 ≤ h < 77     |
| 22     | `worldmap/tiles/spiky06.png`          | 77 ≤ h < 79     |
| 23     | `worldmap/tiles/spiky07.png`          | 78 ≤ h < 80     |

> ⚠️ Note: Tiles 22 and 23 overlap in the range 78 ≤ h < 79.

---

### 🟩 Border Plant Tiles (Map Border / Maximum Altitude)
| Tile # | Image Path                            | Altitude Range  |
|--------|----------------------------------------|-----------------|
| 24     | `worldmap/tiles/borderplant01.png`    | 99 ≤ h < 100    |
| 25     | `worldmap/tiles/borderplant02.png`    | 99 ≤ h < 100    |
| 26     | `worldmap/tiles/borderplant03.png`    | 99 ≤ h < 100    |
| 27     | `worldmap/tiles/borderplant04.png`    | 99 ≤ h < 100    |
| 28     | `worldmap/tiles/borderplant05.png`    | 99 ≤ h < 100    |

---

## 🔥 Inferno Tile Set

This special tile set is used in specific zones like the "Inferno" area.

| Tile # | Image Path                            | Altitude Range  |
|--------|----------------------------------------|-----------------|
| 1      | `worldmap/tiles/tests/lava.png`       | 99 ≤ h < 100    |

---

## 📊 Summary

- **Full Altitude Coverage**: `32 ≤ h < 100`
- **No tiles** cover altitudes below 32 or 100 and above.
- **Overlap**: `spiky06` and `spiky07` both cover part of the 78–79 range.
- **Border/Inferno tiles** share the same final range: `99 ≤ h < 100`.

---

## 📁 Default Background

- **Path**: `worldmap/background.jpg`
- Loaded dynamically alongside tile sets.

---

