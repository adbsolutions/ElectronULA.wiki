The Electron ULA Replacement Board is my attempt to help learn RTL coding and circuit board design using KICAD. It is a new small circuit board which is used as a replacement for the original ULA.

The board is capable of providing the following

1. Replace original ULA with exact same functionality and cycle accuracy
2. Can via selectable switch settings provide

   Mode 7 support

   VGA support

   Increased processor speed up to 4mhz

   MMFS support




Note that 99% of the coding of the Electron ULA RTL is down to Dave (Hoglet). I simply adapted it slightly to work with my board design.

See here for Dave's great work

https://github.com/hoglet67/ElectronFpga

Some history of the development steps below
——————————————————————————————————————————-

I started with board revision 1.0. This board simply provided the physical connectivity to a ULA socket (which needs to be fitted to the Electron Circuit board, the original socket on issue 2 and 4 boards cannot be used) and buffering for an FPGA board called the Eepizza Board (Unfortunately no longer available).

ULA Socket on the Electron circuit board. Note since this was done it was found that the socket holes were slightly too large. I therefore recommend making the socket from 0.1" 2.54mm turned pin headers as per the Bill Of Materials. 

![](https://stardot.org.uk/forums/download/file.php?id=52799&mode=view)

This is a picture of rev 1.0 of the board fitted to the socket.

![](https://stardot.org.uk/forums/download/file.php?id=60240&mode=view)

The Eepizza board plugs into the above board as per the picture below

![](https://stardot.org.uk/forums/download/file.php?id=60241&mode=view)

More info here on fitting a ULA socket to the Electron which accepts the above board. Note the original ULA issue 6 and ULA/socket issue 2 and 4 can also be fitted to this socket. 

Also be aware of the change of socket. The original (and shown in the picture) had holes slightly too large so I recommend making the socket using 0.1" 2.54mm turned pin headers which are a better fit for the pins on the FPGA board. The Bill Of Materials includes these.

https://stardot.org.uk/forums/viewtopic.php?f=3&t=9223&hilit=electron+ula&start=510#p257777

I then moved onto revision 1.01 which integrated an Intel MAX 10 FPGA directly onto the board negating the need for an Eepizza board.

![](https://stardot.org.uk/forums/download/file.php?id=56794&mode=view)

See here

https://stardot.org.uk/forums/viewtopic.php?f=3&t=19463&hilit=electronula

This moved to version 1.02 after some fixes and added a bank of 4 switches which allows the selection of CPU speed and the video interlacing.

![](https://stardot.org.uk/forums/download/file.php?id=57491&mode=view)

The next version 1.03 was a minor change to add some pull-up resistors for the keyboard which made it work better when the processor speed was increased to 4mhz.

The final version 1.04 added a micro SD card socket and extra ROMS to enable the use of MMFS. If you don't want to use the SD card socket as you already have a plus 1 for example then ensure you disable this functionality using the switches as indicated below.

![](https://stardot.org.uk/forums/download/file.php?id=78725&mode=view)

Switch Details
--------------

Switch Off = 1, On = 0 as per physical switch legend

Switch default 4=on, 3=off, 2=on, 1=off

4321 switch order


Video
    
xxx0    SVGA 60Hz

xxx1    RGB 50Hz Interlaced (default)

xx0x    Enable extra plus 1 functions - ROMS and 6522 for MMFS

xx1x    Disable extra plus 1 functions - ROMS and 6522 for MMFS


CPU Speed

00xx		CPU - 1Mhz No Memory Contention

01xx		CPU - 1Mhz/2Mhz Memory Contention in modes 0-3 (Real Electron - Default)

10xx		CPU - 2Mhz No Memory Contention

11xx		CPU - 4Mhz No Memory Contention



NOTE: The 5V/GND input pins should only be used to power the board for programming the FPGA when not connected to the Electron circuit board. These pins are input only, no power can be drawn from them when connected to the Electron as there is a polarity protection diode on the 5V line.