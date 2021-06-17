## Script function: Numpad
> UniversalEdit.Numpad(Message, CurrentNumber, Min, Max, LengthOfInput);

This function expects 5 parameters.
* Message: The message to display.
* CurrentNumber: The current number, which would be returned if the user cancels.
* Min: The min number for the input.
* Max: The max number for the input.
* LengthOfInput: The amount of numbers the user can input.

### Example
```lua
-- The line below will let you enter a number between 0 and 100. It returns 50, if the user cancels.
local Number = UniversalEdit.Numpad("Enter a number.", 50, 0, 100, 3);
```