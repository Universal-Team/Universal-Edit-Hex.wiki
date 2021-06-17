## Script function: BasePath
> UniversalEdit.BasePath();

This function expects 0 parameters.

### Example
```lua
-- The line below returns "sdmc:/3ds/Universal-Edit/" if running on a 3DS, or "/_nds/Universal-Edit/" if running on a DS(i).
local Base = UniversalEdit.BasePath();
```