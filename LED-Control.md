# Description
LED control code is low-level C logic to be able to easily control each LED segement.

# Dependencies
| File         | Functionality     |
|--------------|-------------------|
| led.c        | LED Control function definitions and bridge beam configuration             |
| led.h        | LED Control function declarations and bridge beam data type, bridge beam and LED configuration                    |
| colors.h     | Color and brightness values         |

# Protocol Overview
We are using SPI to control the addressable LED strips. To learn more about the LED strips used visit the Hardware Components page.

# Data Structures
```c
typedef struct ledBeam {
	int ledCount;
	int ledEnabled;
	bool reverse;
} ledBeam;
```
An LED beam corresponds to one vertical column of LED lights in the daisy chain. 
| Data Value | Type | Purpose |
|------------|------|---------|
| ledCount   | int  | Total number of LEDs in the beam |
| ledEnabled | int  | Internal use, keeps track of number of LEDs to light up of the total strip |
| reverse   | bool  | Tells the logic to reverse the direction of the segement in the daisy chain sequence |

# Functions
```c
void spi32(unsigned int c);
```
Sends data using the SPI protocol. 

```c
void sendData(unsigned int *ledArray);
```


```c
void clearStrip(void);
```

```c
void idle(void);
```

```c
void seeFrames(void);
```

```c
int getFrameValue(ledBeam beam, float percentage);
```

```c
int getColor(ledBeam beam);
```

```c
void setFrames(float data[BRIDGE_BEAMS_NUM]);
```

```c
void writeFrames(void);
```