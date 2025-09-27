The Electron ULA Replacement Board is my attempt to help learn RTL coding and circuit board design using KICAD. It is a new small circuit board which is used as a replacement for the original ULA in the Acorn Electron computer.

The board is capable of providing the following

1. Replace original ULA with exact same functionality and cycle accuracy
2. Can, via selectable switch and or keyboard settings provide

   Mode 7 support

   VGA support

   Increased processor speed up to 4mhz

   MMFS support




Note that 99% of the coding of the Electron ULA RTL is down to Dave (Hoglet). I simply adapted it slightly to work with my board design.

See here for Dave's great work

https://github.com/hoglet67/ElectronFpga

NOTE: If you want to compile the VHDL code from source I recommend sticking with version 22.11 build 917 otherwise the ROMs may not work due to the UFM IP changing between versions of Quartus. The UFM is memory within the FPGA which is used to store the ROMs. For some reason the speed of the UFM appears to change between versions.

Some history of the development process below
------------

I started with board revision 1.0. This board simply provided the physical connectivity to a ULA socket and buffering for an FPGA board called the EEpizza Board (Unfortunately no longer available). Note the board only connects to a PGA type socket which needs to replace the original on issue 2/4 boards.

The picture below shows the ULA PGA socket on the Electron circuit board. Note you can also make the socket from 0.1" 2.54mm turned pin headers as per the Bill Of Materials. Ensure you fit the board to the pin header socket before soldering them in to ensure correct alignment.

More info here on fitting a ULA socket to the Electron which accepts the below board. Note the original ULA issue 6 and ULA/socket issue 2 and 4 can also be fitted to this socket.

https://stardot.org.uk/forums/viewtopic.php?f=3&t=9223&hilit=electron+ula&start=510#p257777

![](https://stardot.org.uk/forums/download/file.php?id=52799&mode=view)

This is a picture of rev 1.0 of the board fitted to the socket.

![](https://stardot.org.uk/forums/download/file.php?id=60240&mode=view)

The Eepizza board plugs into the above board as per the picture below

![](https://stardot.org.uk/forums/download/file.php?id=60241&mode=view)

I then moved onto revision 1.01 which integrated an Intel MAX 10 FPGA directly onto the board negating the need for an Eepizza board.

![](https://stardot.org.uk/forums/download/file.php?id=56794&mode=view)

See here

https://stardot.org.uk/forums/viewtopic.php?f=3&t=19463&hilit=electronula

This moved to version 1.02 after some fixes and added a bank of 4 switches which allows the selection of CPU speed and the video interlacing.

![](https://stardot.org.uk/forums/download/file.php?id=57491&mode=view)

The next version 1.03 (not shown) was a minor change to add some pull-up resistors for the keyboard which made it work better when the processor speed was increased to 4mhz.

The next version 1.04 added a micro SD card socket and extra ROMS in the FPGA to enable the use of MMFS. If you don't want to use the SD card socket as you already have a Plus 1 for example then ensure you disable this functionality using the switches as indicated below.

![](https://stardot.org.uk/forums/download/file.php?id=78725&mode=view)

Switch Details
------------

Switch Off = 1, On = 0 as per physical switch legend

Switch default 4=on, 3=off, 2=on, 1=off

4321 switch order


Video
    
xxx0    VGA 60Hz

xxx1    RGB 50Hz Interlaced (default)

MMFS

xx0x    Enable extra hardware (6522) and ROMS for MMFS (default)

xx1x    Disable extra hardware (6522) and ROMS for MMFS


CPU Speed

00xx		CPU - 1Mhz No Memory Contention

01xx		CPU - 1Mhz/2Mhz Memory Contention in modes 0-3 (As per real ULA - default)

10xx		CPU - 2Mhz No Memory Contention

11xx		CPU - 4Mhz No Memory Contention (Requires 6502 with 4Mhz support)

The final version 1.05 fixed an issue with the NMI signal on an issue 2/4 Electron circuit board. This signal needs a pull up resistor which exists on the issue 6 Electron circuit board but not the issue 2/4 board. I therefore added the pull up to this version of the ULA board. I also changed the pull ups on the IRQ and RST signals from 3.3V to 5V to provide greater noise immunity. Finally I added some 33 ohm inline data bus resistors to help reduce the noise from the LVC4245 buffers which have a fast rise time. Picture of the final version 1.05 board below

![](https://stardot.org.uk/forums/download/file.php?id=93730&mode=view)

Final Kicad view of both sides

![ElectronULA_Front](https://github.com/EquasysIT/ElectronULA/assets/64793640/ae9a80bd-c915-4511-a97c-8f8f572b4eab)
![ElectronULA_Back](https://github.com/EquasysIT/ElectronULA/assets/64793640/c80d0f59-4fd0-4425-a162-677bd87fac93)

NOTE: The 5V/GND input pins should only be used to power the board for programming the FPGA when not connected to the Electron circuit board. These pins are input only, no power can be drawn from them when connected to the Electron as there is a polarity protection diode on the 5V line.