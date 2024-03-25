# Description
LED control code is low-level C logic to be able to easily control each LED segement.

# Dependencies
| File         | Functionality     |
|--------------|-------------------|
| led.c        | LED Control function definitions and bridge beam configuration             |
| led.h        | LED Control function declarations and bridge beam data type, bridge beam and LED configuration                    |
| colors.h     | Color and brightness values         |

# Functions
```c
void spi32(unsigned int c);
```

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