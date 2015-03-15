After compiling the bootloader, dct and project binaries you are ready to flash. <br />
waf_bootload....bin should be flashed to 0x8000000<br />
dct.bin should be flashed to 0x8004000 <br />
out.bin should be flashed at 0x8008000 <br />

To flash my EMW3162 I used a buspirate, now a days i use JLINK (available at seeedstudio). <br />
Update the firmware of the buspirate so it supports JTAG.<br /><br />

I did flashed it a couple of times via the buspirate, but this was very hard. The missing NJRST is a big problem. Just buy a JLINK via china for +/- 15$.<br />

![](https://cdn.hackaday.io/images/8511601426024822466.jpg)

Download openocd (opensource jtag flash tool) <br />
I added a buspirate and jlink config file for openocd in the projects dir. <br /> <br />

In the /projects folder is a Makefile.common which included the flash command. <br /> ELF files already hold the correct offset to flash these binaries. If you stripped them you should use an offset<br />

For JLINK: make download
For buspirate: make download_bus


    sudo openocd -f ./jlink.cfg -c "init" -c "halt" -c "flash write_image erase bootloader.stripped.elf"  -c shutdown 

    sudo openocd -f ./jlink.cfg -c "init" -c "halt" -c "flash write_image erase DCT.stripped.elf" -c shutdown

    sudo openocd -f ./jlink.cfg -c "init" -c "halt" -c "flash write_image erase out.stripped.elf" -c shutdown
