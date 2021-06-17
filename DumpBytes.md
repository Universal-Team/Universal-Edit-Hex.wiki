## Script function: DumpBytes
> UniversalEdit.DumpBytes(Offset, Size, Output);

This function expects 3 parameters.
* Offset: The offset from where to dump.
* Size: The size in bytes to dump.
* Output: The filepath to where to store the dump.

### Examples
```lua
-- The line below will dump, backup whatever you call it the first 0x50 bytes to a file placed at `sdmc:/3ds/Universal-Edit/Hex-Editor/Dump.bin`.
UniversalEdit.DumpBytes(0x0, 0x50, "sdmc:/3ds/Universal-Edit/Hex-Editor/Dump.bin");
```