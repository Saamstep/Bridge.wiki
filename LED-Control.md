# Description
LED control code is low-level C logic to be able to easily control each LED segement.

# Dependencies
| File         | Functionality     |
|--------------|-------------------|
| led.c        | LED Control function definitions and bridge beam configuration             |
| led.h        | LED Control function declarations and bridge beam data type, bridge beam and LED configuration                    |
| colors.h     | Color and brightness values         |

# Functions
```c void spi32(unsigned int c);```
void sendData(unsigned int *ledArray);
void clearStrip(void);
void idle(void);
void seeFrames(void);
int getFrameValue(ledBeam beam, float percentage);
int getColor(ledBeam beam);
void setFrames(float data[BRIDGE_BEAMS_NUM]);
void writeFrames(void);