You need to create 3 binary files, Bootloader, DCT, project <br /><br />

#### Bootloader and DCT:  <br />
Go into WICED_SRC.  <br />
Execute build.sh(or "make EMW3162-FreeRTOS-LwIP")  <br />
This will compile the binaries and copy them to WICED_BIN/bin  <br />  <br />

Go into the projects folder (fix the symlink which is absolute ;))  <br />
"make"  <br />
Will compile the sources and output binaries to projects/ap-sta/bin <br />
These binaries are the binaries that should be flashed to EMW3162 via JTAG <br /> <br />

"make download" <br />
Will kick openocd(with buspirate config) and start flashing the binaries <br />
