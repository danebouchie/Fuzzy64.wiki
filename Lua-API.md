# Lua API

Fuzzy64 runs off Lua scripts

## Event Calls
*These functions can optionally be defined. Fuzzy64 will execute these functions during their specific events. It is up to you to define them.*

### `function Fuzzer:start()`
* Called during the start of the fuzzer shortly after the Lua file is loaded.
* Args: 
  * (none)
* Return Value: (none)

### `function Fuzzer:stop()`
* Called when the program is closed or stopped.
* Args: 
  * (none)
* Return Value: (none)

### `function Fuzzer:update()`
* Called every "Frame". This is actually during every vertical interrupt (VI).
* Args: 
  * (none)
* Return Value: (none)

### `function Fuzzer:getInput(inputs)`
* Called when an input is requested to be read by the N64. 
* Args: 
  * `inputs`: a shorted equivalent of `Fuzzer:Inputs`. `inputs` can therefore be used exactly like `Fuzzer:Inputs`. It was added for a shortened variable name and simplicity.
* Return Value: (none)

## Save State Functions

### `Fuzzer:loadState(filepath)`
* Loads a save-state from a given file path. Save-state types accepted are mupen64plus and Project64 save-states.
* Args:
  * `filepath`: a string containing the filename/path to the file.
* Return Value: (none)

### `Fuzzer:saveState(filepath)`
* Saves a save-state to the given file path. Files are saved as mupen64plus save-states.
* Args:
  * `filepath`: a string containing the filename/path to the file.
* Return Value: (none)

## Input Functions

### `Fuzzer:Inputs:getA()`
* Gets the current status of the `A` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getB()`
* Gets the current status of the `B` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getStart()`
* Gets the current status of the `Start` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getZ()`
* Gets the current status of the `Z` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getL()`
* Gets the current status of the `L` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getR()`
* Gets the current status of the `R` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getC_up()`
* Gets the current status of the `C-Up` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getC_down()`
* Gets the current status of the `C-Down` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getC_right()`
* Gets the current status of the `C-Right` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getC_left()`
* Gets the current status of the `C-Left` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getD_up()`
* Gets the current status of the `D-Up` button.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getD_down()`
* Gets the current status of the `D-Down` button on the `D-pad`.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getD_right()`
* Gets the current status of the `D-Right` button on the `D-pad`.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getD_left()`
* Gets the current status of the `D-Left` button on the `D-pad`.
* Args:
  * (none)
* Return Value: `true` if the button is currently set (pressed). `false` if not set (not pressed).

### `Fuzzer:Inputs:getAnalogDir()`
* Gets the current direction of the `analog` control stick.
* Args:
  * (none)
* Return Value: a number in radians of the direction of the `analog` control stick.

### `Fuzzer:Inputs:getAnalogMag()`
* Gets the current magnitude of the `analog` control stick.
* Args:
  * (none)
* Return Value: a number between `-128*sqrt(2)`and `127*sqrt(2)` indicating the magnitude. (This is because the x-axis and y-axis range from `-128` and `127`)

### `Fuzzer:Inputs:getAnalogX()`'
* Gets the current x-axis value of the `analog` control stick.
* Args:
  * (none)
* Return Value: The signed-byte value of the x-axis ranging from `-128` and `127`.

### `Fuzzer:Inputs:getAnalogY()`
* Gets the current y-axis value of the `analog` control stick.
* Args:
  * (none)
* Return Value: The signed-byte value of the y-axis ranging from `-128` and `127`.

### `Fuzzer:Inputs:getRaw()`
* Gets the raw 32-bit value of collective input. The format is the input format used in most emulators and *.m64 files.
* X and Y axes (respectively) are single byte values making up the least significant 2 bytes. (Y axis is LSB)
* Button values make up the most significant 2 bytes (16-bits) by OR-ing together values for whichever of the following are pressed:
  * 0x0001 C-Right
  * 0x0002 C-Left
  * 0x0004 C-Down
  * 0x0008 C-Up
  * 0x0010 R
  * 0x0020 L
  * 0x0040 (reserved)
  * 0x0080 (reserved)
  * 0x0100 Digital Pad Right
  * 0x0200 Digital Pad Left
  * 0x0400 Digital Pad Down
  * 0x0800 Digital Pad Up
  * 0x1000 Start
  * 0x2000 Z
  * 0x4000 B
  * 0x8000 A
* Args:
  * (none)
* Return Value: The 32-bit raw input value in the format described above.

### `Fuzzer:Inputs:toggleA()`

### `Fuzzer:Inputs:toggleB()`

### `Fuzzer:Inputs:toggleStart()`

### `Fuzzer:Inputs:toggleZ()`

### `Fuzzer:Inputs:toggleL()`

### `Fuzzer:Inputs:toggleR()`

### `Fuzzer:Inputs:toggleC_up()`

### `Fuzzer:Inputs:toggleC_down()`

### `Fuzzer:Inputs:toggleC_right()`

### `Fuzzer:Inputs:toggleC_left()`

### `Fuzzer:Inputs:toggleD_up()`

### `Fuzzer:Inputs:toggleD_down()`

### `Fuzzer:Inputs:toggleD_right()`

### `Fuzzer:Inputs:toggleD_left()`

### `Fuzzer:Inputs:setA(value)`

### `Fuzzer:Inputs:setB(value)`

### `Fuzzer:Inputs:setStart(value)`

### `Fuzzer:Inputs:setZ(value)`

### `Fuzzer:Inputs:setL(value)`

### `Fuzzer:Inputs:setR(value)`

### `Fuzzer:Inputs:setC_up(value)`

### `Fuzzer:Inputs:setC_down(value)`

### `Fuzzer:Inputs:setC_right(value)`

### `Fuzzer:Inputs:setC_left(value)`

### `Fuzzer:Inputs:setD_up(value)`

### `Fuzzer:Inputs:setD_down(value)`

### `Fuzzer:Inputs:setD_right(value)`

### `Fuzzer:Inputs:setD_left(value)`

### `Fuzzer:Inputs:setAnalog(magnitude, direction)`

### `Fuzzer:Inputs:setAnalogX(value)`

### `Fuzzer:Inputs:setAnalogY(value)`

### `Fuzzer:Inputs:setRaw(value)`

## Memory Functions

### `Fuzzer:getChar(address)`

### `Fuzzer:getByte(address)`

### `Fuzzer:getShort(address)`

### `Fuzzer:getUShort(address)`

### `Fuzzer:getInt(address)`

### `Fuzzer:getUInt(address)`

### `Fuzzer:getFloat(address)`

### `Fuzzer:getDouble(address)`

### `Fuzzer:setChar(address, value)`

### `Fuzzer:setByte(address, value)`

### `Fuzzer:setShort(address, value)`

### `Fuzzer:setUShort(address, value)`

### `Fuzzer:setInt(address, value)`

### `Fuzzer:setUInt(address, value)`

### `Fuzzer:setLong(address, value)`

### `Fuzzer:setULong(address, value)`

### `Fuzzer:setFloat(address, value)`

### `Fuzzer:setDouble(address, value)`

## M64 File Object Functions

### `Fuzzer:openM64(filepath)`

### *Note the following functions require a local object `m64` created from Fuzzer:openM64() above:*

### `m64:close()`

### `m64:getPosition()`

### `m64:setPosition(position)`

### `m64:isFinished()`

### `m64:getInputAt(pos)`

### `m64:getNextInput()`