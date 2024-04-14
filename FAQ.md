# Frequently Asked Questions

## I see blue LEDs appear when the red/white idle pattern shows up.
> For each blue LED you see, add that number to the `LED_COUNT` variable in `led.h`.

## The LEDs are random colors and/or extremely bright and are not responding to the music at all.
> Ensure that the 2 data wires & ground wire at the start of the LED strip chain are connected properly and securely. 

## The LEDs are frozen, but music is playing.
> Ensure the correct text file name (with the .txt extension) is in the `songs.h` file.

## The board is frozen, the LED lights are stuck and no music is playing.
> Ensure the correct wav file name and text file name is in `songs.h`. Audio files should be 48kHz 16 bit for best results.

## There is no audio output, but the lights are displaying correctly.
> Make sure the speaker is connected to the 3.5mm on the STM32 board and the USB power cable is connected to the power distribution block. The right speaker also has a volume knob that doubles as an physical off switch. You should see a BLUE light on the right speaker indicating it is on.

## Why did you only light up one side of the bridge?
> People passing by cannot see the other side when you are tabling for the ECEN department.

## How do the textfiles get created?
> See: [Audio Processing](Audio-Processing)