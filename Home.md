First, this is my first attempt to write a manual.

I normally don't explain things too much in detail, so if anybody has questions or issues please contact me.

Here we go...

#### My setup:
Linux debian 7(on the unstable repositories)
ARM GNU GCC 4.9-2014-q4-major (https://launchpad.net/gcc-arm-embedded)
Buspirate v3.6 latest firmware
OpenOCD (i got no clew :P)

#### Status:
This project was made as https://github.com/willemwouters/EMW3162 as a beginning.<br />
I edited a lot of Makefile to make sure the WICED_SRC sources are compiled as library.<br />
I export all the stuff i need in the buildprocess to WICED_BIN.<br /><br />

Copied the AP-STA app sources from WICED_SRC/apps to projects/ap-sta <br />
And created a Makefile that compiles the sources and links them against the WICED_BIN libraries<br /><br />

Flash the stuff, and your WiFi AP is born