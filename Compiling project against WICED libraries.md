I copied the WICED_SRC/apps/snip/apsta to projects/ap-sta.
Added a symlink to bsp from WICED_BIN

Created a Makefile which links the libraries.

"make"
Compiles the sources and links the libaries, output to ./bin

"make download"
Will kick openocd to start flashing the binaries