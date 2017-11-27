Welcome to the 16_LED_LV5235_board wiki!

This board uses a LV5235 from ON Semiconductor to drive 16 LEDs in a 4x4 array.  The LV5235 LED driver can control up to 18 LEDs in either PWM or constant current mode.  The LV5235 is controlled using an I2C interface so that each LED can be turned on and off independently.

A Labview VI is also presented which can act as an I2C master to control the board with a GUI interface.  The Labview VI has controls for the LED drive current and the On/Off state for each of the 16 LEDs.  When a control is changed, it will program all of the registers necessary to set up the LV5235.

The LEDs can be any type of LED, for example 16 White LEDs, 4 each of White/Green/Blue/Red, or 8 White and 8 IR leds.  The labview program can then be used to control which color LEDs are on at a particular time.
