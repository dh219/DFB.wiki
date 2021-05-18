## Getting the DSP to work under Rev 3

The DSP proved to be the hardest on-board nut to crack. It's peculiar in the Falcon in that it has only an 8 bit bus which means all bus cycles to it have to be handled differently by the 030 and the circuitry to do that on the Falcon's motherboard is separate to all the other bus cycle logic.

### The bus (port) width & the control signals

The 32 bit Motorola chips (020 and above) can handle accessing peripherals with varying bus sizes. They can support an 8 bit bus, wired to the [b]top[/b] 8 data lines, a 16 bit bus, wired to the [b]top[/b] 16 and the full 32 bits.

This works because when the 030 asks for data it's told at each cycle how big the data bus width (or port, as it calls it) is via the three cycle termination control lines: STERM, DSACK1 and DSACK0.

STERM always means a 32 bit port. This is never used when accessing the Falcon's motherboard as physically only 16 pins are connected.

DSACK[1:0], however can indicate three different port sizes. 00 means 32 bit (again, not used), 01 means 16 bit and, cruically, 10 means 8 bit.

The Falcon doesn't give us DSACK[1:0], however, it gives us an ST-style DTACK signal. We therefore have to identify accesses to the DSP and translate that DTACK signal into DSACK 10. All other calls to the ST bus are 16 bit so we normally translate it to 01.

_At all times we're speaking about the width of the physical port. The number of data lines connected between the 030 and whatever it's speaking to. This is not the same as byte, word or longword transfers -- they are handled in as many cycles as is needed and are not related to port width._

### Caching

OK, I'd figured out the port size issue with Rev 2, but ...
