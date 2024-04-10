# Description
LED control code is low-level C logic to be able to easily control each LED segement.

# File Structure
| File         | Functionality     |
|--------------|-------------------|
| led.c        | LED Control function definitions and bridge beam configuration             |
| led.h        | LED Control function declarations and bridge beam data type, bridge beam and LED configuration                    |
| colors.h     | Color and brightness values         |

# Protocol Overview
We are using SPI to control the addressable LED strips. To learn more about the LED strips used visit the [Hardware Components](hardware-components#control) page.

# Data Structures
```c
typedef struct ledBeam {
	int ledCount;
	int ledEnabled;
	bool reverse;
} ledBeam;
```
An LED beam corresponds to one vertical column of LED lights in the daisy chain. 
| Member     | Type | Purpose |
|------------|------|---------|
| ledCount   | int  | Total number of LEDs in the beam |
| ledEnabled | int  | Internal use, keeps track of number of LEDs to light up of the total strip |
| reverse    | bool  | Tells the logic to reverse the direction of the segement in the daisy chain sequence |

# Functions
```c
void spi32(unsigned int c);
```
Sends data using the SPI protocol. 

**Calls**
- `HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState)`
***

```c
void sendData(unsigned int *ledArray);
```
Sends data to each individual LED using the ledArray array of unsigned ints. 

**Calls**
- `spi(unsigned int c)`

***

```c
void clearStrip(void);
```
Turns all LED lights off.

**Calls**
- `sendData(unsigned int *ledArray)`

***

```c
void idle(void);
```
Idle animation for LED strips.

**Calls**
- `sendData(unsigned int *ledArray)`

***

```c
void seeFrames(void);
```
Visualize each beam to confirm correct configuration. Unused LEDs (if any) will show up BLUE.

**Calls**
- `sendData(unsigned int *ledArray)`

***

```c
int getFrameValue(ledBeam beam, float percentage);
```
Returns the number of LEDs to enable for a specific beam based on a passed in percentage value. 

***

```c
int getColor(ledBeam beam);
```
Sets the specific color based on number of LEDs to enable / intensity.

***

```c
int getColorMulti(ledBeam beam, int ledNum)
```
Sets the color based on the current LED index in the beam with the option of four colors as shown below.
GREEN --> YELLOW --> ORANGE --> RED

***

```c
void setFrames(float data[BRIDGE_BEAMS_NUM]);
```
Change ledEnabled in the beamBuffer data structure to the right number of LEDs to turn on for each beam. 

**Calls**
- `getFrameValue()`

***

```c
void writeFrames(void);
```

**Calls**
- `clearStrip()`
- `sendData(unsigned int *ledArray)`