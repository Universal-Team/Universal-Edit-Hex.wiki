## Script function: SelectList
> UniversalEdit.SelectList(Message, TableOfContent);

This function expects 2 parameters.
* Message: The message to display of what should be selected.
* TableOfContents: The table of contents, from which you can select.

### Example
```lua
-- The line below lets you select between 3 colors with the message 'Select a color.'.
local Selection = UniversalEdit.SelectList("Select a color.", { "Red", "Green", "Blue" });

-- Here is a proper checking example of the input.
if (Selection == 0) then -- Selected Red.
    -- Do something with red.
elseif (Selection == 1) then -- Selected Green.
    -- Do something with green.
elseif (Selection == 2) then -- Selected Blue.
    -- Do something with blue.
else -- That'd be everything that is NOT 0, 1 or 2. If the user cancelled the selection, it returns -1, so keep that in mind!
    -- Cancel or something.
end