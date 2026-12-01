# The Farmer Was Replaced

I wrote these farm automation scripts for *The Farmer Was Replaced* to practice Python, drawing on my C++ experience. The scripts run inside the game and use its drone, inventory, and crop APIs. [Find the game on Steam](https://store.steampowered.com/app/2060160/The_Farmer_Was_Replaced/).

## Running the farm

1. Open the game's code editor. Create a script for each helper (`buySeeds`, `myHarvest`, `myMove`, `toPlant`, and `waterPlants`) and copy in the matching file's contents.
2. Create a script named `main`, copy in `main.py`, and make the helper functions available to their callers. This snapshot calls the helpers by name and has no import statements. If your game version requires explicit imports between scripts, add them in the in-game editor.
3. Run `main` and stop it from the editor when you're done. It loops continuously. The game needs to provide the referenced crop and item types and APIs, including `trade()` and the seed and water tank items. Compatibility with other game versions is unverified.

## Farm layout

`main.py` checks inventory, attempts to restock below its thresholds, and calls the crop and movement helpers. The drone moves north through a column and advances east after wrapping to the bottom. When it encounters a hedge, it moves north and skips the farming routine for that iteration.

| Column (zero-based x) | Crop routine |
| --- | --- |
| 0 | Harvests grass |
| 1 and 3 | Tends pumpkins where `0 < y < world size - 2`, and bushes elsewhere |
| 2 and 4 | Tends pumpkins where `0 < y < world size - 2`, and trees elsewhere |
| 5 | Tends carrots |
| 6 | Tends a sunflower on the highest y-coordinate and carrots elsewhere |

The full layout needs at least seven columns. The drone still visits columns beyond index 6 on larger farms, but the crop routine has no assignment for them.

## Scripts

| File | Purpose |
| --- | --- |
| `main.py` | Runs the farming loop and sets restocking thresholds for carrot, pumpkin, and sunflower seeds, empty tanks, and fertilizer. |
| `buySeeds.py` | Calls `trade()` once when the given stock count is below its threshold. |
| `myHarvest.py` | Chooses crop, harvest, and watering actions based on the drone's coordinates. |
| `myMove.py` | Moves north and tracks when to advance east to the next column. |
| `toPlant.py` | Handles tilling, using fertilizer on bushes when available, harvesting, and planting. It also checks for a sunflower measurement of 15. |
| `waterPlants.py` | Uses a filled water tank when the tile is below the requested water level and a tank is available. |
| `odd.py` | Unused helper that returns `True` for 1, 3, 5, and 7. Other values return implicitly. |
| `reset.py` | Standalone script that calls the game's `clear()`. Run it separately only when you intend to clear the farm. |

I wasn't paid to share this project. The scripts are provided as is, without warranty.
