# Configuration Steps
1. Open `led.h`
2. Set `BRIDGE_BEAMS_NUM` to the number of vertical LED beams the bridge contains.
3. Set `LED_COUNT` to the total number of individual LEDs. Excess LEDs is okay, for example if you have 5 beams of 10 LEDs you would have 50 LEDs in total, but if your strip(s) in total when chained together are 60 LEDs you would enter 60.
4. Open `led.c`
5. Modify the `beamBuffer` array as described in the following section.

## Beam Buffer Configuration
- Each struct represents on beam of LEDs. They have 3 predefined value as listed in the structs declaration.
```c
// led.h
typedef struct ledBeam {
	int ledCount;
	int ledEnabled;
	bool reverse;
} ledBeam;

extern ledBeam beamBuffer[BRIDGE_BEAMS_NUM];
```
- You will have `BRIDGE_BEAMS_NUM` total structs within the `beamBuffer` array.
- Each set of braces {} initializes one element of the array with values for the ledCount, ledEnabled, and reverse members. See more about the meaning of these values in [LED Control](/led-control#data-structures) page.
- Always initialize ledEnabled as 0.
- If LED strips are daisy chained, the value of `reverse` should alternate.