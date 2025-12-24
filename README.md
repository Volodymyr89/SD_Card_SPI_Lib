Simple library with basic functions to work with SD card using SPI interface.
Sincs STMF10x don't have SDMMC you need to replace your "user_diskio.c" and "user_diskio.h" with one included here.
Here you will find :
CreateDirectorySDCard 
PutTimestamp 
WriteSDCard 
ReadSDCard 
If you have advices or ideas how to expand this lib please feel free to contact me volodymyrb89@gmail.com
Tested on STMF103
