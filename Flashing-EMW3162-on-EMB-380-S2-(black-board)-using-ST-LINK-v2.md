## Wiring
The ST LINK v2 programmer uses SWD transport to program the board.

SWD has 3 signals :  
- SWDIO  
- SWCLK  
- RESET  

I added a reference for the wiring of ST LINK to the JTAG header on the EMB:  
<https://github.com/Simon-L/EMW3162_WICED/blob/master/doc/EMW3162_quickref_emb_stlink.pdf>

The connection I use is as follows:  
**ST LINK <-> JTAG HEADER**  
JTRST <-> NJTRST  
SWDIO <-> SWDIO  
SWCLK <-> SWCLK  
GND <-> GND  

I added `stlinkv2.cfg` in some projects, it contains the commands for OpenOCD taken from MXCHIP files:  
<https://github.com/Simon-L/EMW3162_WICED/blob/master/projects/examples/udp_receive/stlinkv2.cfg>  

In my experience, I keep having an error about incorrect JTAG values:
```
Error: jtag status contains invalid mode value - communication failure
Polling target failed, GDB will be halted. Polling again in 100ms
```
The closest reference to that error I found is related to NuttX RTOS but it's very similar:  
<http://nuttx.org/doku.php?id=wiki:howtos:jtag-debugging>

To avoid that error I use a solution similar to the one suggested.
Before flashing, hold the Reset button down, run the make or the OpenOCD command and release the reset button when you see that OpenOCD has successfully connected and reports the breakpoints on the target.