## Script function: Write
> UniversalEdit.Write(Offset, TableToWrite, DataType, Endian);

This function expects at least 2 parameters, but can have 2 optional ones.
* Offset: The offset to where to write to the current file.
* TableToWrite: The table of values to write.
* DataType (Optional): The datatype to write. See below for valid types. It defaults to `"uint8_t"`.
* Endian (Optional): The Endian to write. `false` for Little Endian, `true` for Big Endian. It defaults to `Little Endian`.

### Available Types
The following types are available:
* `uint8_t`, `u8`: 1 byte.
* `uint16_t`, `u16`: 2 byte.
* `uint32_t`, `u32`: 4 byte.

The type needs to be specified as a string, like `"uint8_t"`.

### Example
```lua
-- The line below will write 0x0, 0x50, 0x30 as single bytes to offset 0x50 in Little Endian.
UniversalEdit.Write(0x50, { 0x0, 0x50, 0x30 });

-- The line below will write 0x11223344, 0x44332211 as 4 byte values to offset 0x70 in Big Endian.
UniversalEdit.Write(0x70, { 0x11223344, 0x44332211 }, "uint32_t", true);
```
