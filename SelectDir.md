## Script function: SelectDir
> UniversalEdit.SelectDir(Message, StartPath);

This function expects 2 parameters.
* Message: The message to display.
* StartPath: The path where to start the directory browser.

### Example
```lua
-- The line below lets you select a directory starting at `sdmc:/3ds/Universal-Edit/`.
local Dir = UniversalEdit.SelectDir("Select a directory.", "sdmc:/3ds/Universal-Edit/");

-- Keep in mind, that it returns "" if the user cancels. It will return if successfully selected the path with a trailing slash, like this: 'sdmc:/Test/'.
```