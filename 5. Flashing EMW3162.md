After compiling the bootloader, dct and project binaries you are ready to flash. <br />
waf_bootload....bin should be flashed to 0x8000000<br />
dct.bin should be flashed to 0x8004000 <br />
out.bin should be flashed at 0x8008000 <br />

To flash my EMW3162 I use a buspirate (available at seeedstudio). <br />
Update the firmware of the buspirate so it supports JTAG.<br /><br />

Hook the buspirate via JTAG to EMW3162.<br />
Pinout:<br />
http://umeahackerspace.se/wp-content/uploads/2013/03/buspirate_serial_pinout_connections_by_sparkfun-800x392.png<br /><br />

Download openocd (opensource jtag flash tool) <br />
I added a buspirate config file for openocd in the projects dir. <br /> <br />

In the projects/ap-sta is a Makefile which included the flash command. <br /> ELF files already hold the correct offset to flash these binaries. If you stripped them you should use an offset<br />

    sudo openocd -f ./bus.cfg -c "init" -c "halt" -c "flash write_image erase bootloader.stripped.elf"  -c shutdown 

    sudo openocd -f ./bus.cfg -c "init" -c "halt" -c "flash write_image erase DCT.stripped.elf" -c shutdown

    sudo openocd -f ./bus.cfg -c "init" -c "halt" -c "flash write_image erase out.stripped.elf" -c shutdown
