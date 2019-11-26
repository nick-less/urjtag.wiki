Welcome to the urjtag wiki!

This is a sample log of how to use urjtag for flashing a SPI flash device, the board used in this example consists of two XC9572XL clpd, one of them with a SST25VF020B connected.

the whole thing is rather slow, because every bit has to be transfered via boundary scan. 

```
UrJTAG 2018.09 #
Copyright (C) 2002, 2003 ETC s.r.o.
Copyright (C) 2007, 2008, 2009 Kolja Waschk and the respective authors

UrJTAG is free software, covered by the GNU General Public License, and you are
welcome to change it and/or distribute copies of it under certain conditions.
There is absolutely no warranty for UrJTAG.

warning: UrJTAG may damage your hardware!
Type "quit" to exit, "help" for help.

jtag> cable usbblaster
Connected to libftdi driver.
jtag> detect
IR length: 16
Chain length: 2
Device Id: 01011001011000000100000010010011 (0x59604093)
  Manufacturer: Xilinx (0x093)
  Part(0):      xc9572xl (0x9604)
  Stepping:     5
  Filename:     /usr/local/share/urjtag/xilinx/xc9572xl/xc9572xl_cs48
Device Id: 01011001011000000100000010010011 (0x59604093)
  Manufacturer: Xilinx (0x093)
  Part(1):      xc9572xl (0x9604)
  Stepping:     5
  Filename:     /usr/local/share/urjtag/xilinx/xc9572xl/xc9572xl_cs48
jtag> part 0
jtag> initbus spi MOSI=PB01_01 MISO=PB01_07 SCK=PB03_16 NCS=PB03_04
Initialized bus 1, active bus 0
jtag> bus 1
jtag> print
 No. Manufacturer              Part                 Stepping Instruction          Register                        
-------------------------------------------------------------------------------------------------------------------
   0 Xilinx                    xc9572xl             5        BYPASS               BYPASS                          

Active bus:
*1: SPI Flash bus driver via BSR (JTAG part No. 0)
	start: 0x00000000, length: 0x01000000, data width: 8 bit, (SPI)
jtag> detectflash 0
SPI Flash
Query identification string:
	Primary Algorithm Command Set and Control Interface ID Code: 0x00BF (unknown!!!)
	Alternate Algorithm Command Set and Control Interface ID Code: 0x258C (unknown!!!)
Query system interface information:
	Vcc Logic Supply Minimum Write/Erase or Write voltage: 0 mV
	Vcc Logic Supply Maximum Write/Erase or Write voltage: 0 mV
	Vpp [Programming] Supply Minimum Write/Erase voltage: 0 mV
	Vpp [Programming] Supply Maximum Write/Erase voltage: 0 mV
	Typical timeout per single byte/word program: 0 us
	Typical timeout for maximum-size multi-byte program: 0 us
	Typical timeout per individual block erase: 0 ms
	Typical timeout for full chip erase: 0 ms
	Maximum timeout for byte/word program: 0 us
	Maximum timeout for multi-byte program: 0 us
	Maximum timeout per individual block erase: 0 ms
	Maximum timeout for chip erase: 0 ms
Device geometry definition:
	Device Size: 262144 B (256 KiB, 0 MiB)
	Flash Device Interface Code description: 0x0000 (x8)
	Maximum number of bytes in multi-byte program: 1
	Number of Erase Block Regions within device: 1
	Erase Block Region Information:
		Region 0:
			Erase Block Size: 4096 B (4 KiB)
			Number of Erase Blocks: 64
jtag> eraseflash 0 10
spi_flash_print_info
Chip: SST25VF020B

Erasing 10 Flash blocks from address 0x0
(100% Completed) FLASH Block 9 : Unlocking ... Erasing ... Ok.                

Erasing Completed.
jtag> flashmem  0 ../../emu816/native/flashImage.bin
spi_flash_print_info
Chip: SST25VF020B
program:

block 0 unlocked
erasing block 0: 0
using word mode programming

block 1 unlocked
erasing block 1: 0
using word mode programming

block 2 unlocked
erasing block 2: 0
using word mode programming

block 3 unlocked
erasing block 3: 0
using word mode programming

block 4 unlocked
erasing block 4: 0
using word mode programming
addr: 0x000048FF
verify:
addr: 0x000048FF
Done.
```