# Compair

![Compair](images/Compair.png)

_... is a Dual Window Comparator inspired by the joranalogue compare2._

## What does it do?
**Compair** checks if the input voltage is within a range specified by two parameters.

## How is it used?
* **POSITION** knob sets the center of the window to a value between -5V and +5V (OV default).
* **WIDTH** knob sets the size of the window to values between 0.01V and 10V (5V default).

The CV inputs for each parameter are added to the voltage set by the Knobs.

All inputs of channel B are normalized to their counterpart on channel A.

Lights to the left and right of each input indicate whether the input signal is below or above the window limits.

## What comes out of this?
Channel outputs
* **G** - GATE goes high (+5V) if the input is within the window
* **!G** - NOT Inversion of the G output

Logic Section  outputs
* **A** - AND goes high (+5V) if both inputs are in their windows
* **O** - OR  goes high (+5V) if either input is within its window
* **X** - XOR goes high (+5V) if one input is in its window and the other one is not
* **F** - FLIP FLOP changes state between 0V and +5V whenever XOR goes high

## So, what can i do with this!?
* ...