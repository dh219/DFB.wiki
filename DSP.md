## Getting the DSP to work under Rev 3

The DSP proved to be the hardest on-board nut to crack. It's peculiar in the Falcon in that it has only an 8 bit bus which means all bus cycles to it have to be handled differently by the 030 and the circuitry to do that on the Falcon's motherboard is separate to all the other bus cycle logic.

### The bus (port) width & the control signals

The 32 bit Motorola chips (020 and above) can handle accessing peripherals with varying bus sizes. They can support an 8 bit bus, wired to the [b]top[/b] 8 data lines, a 16 bit bus, wired to the [b]top[/b] 16 and the full 32 bits.

This works because when the 030 asks for data it's told at each cycle how big the data bus width (or port, as it calls it) is via the three cycle termination control lines: STERM, DSACK1 and DSACK0.

STERM always means a 32 bit port. This is never used when accessing the Falcon's motherboard as physically only 16 pins are connected.

DSACK[1:0], however can indicate three different port sizes. 00 means 32 bit (again, not used), 01 means 16 bit and, cruically, 10 means 8 bit (11 is the inactive state).

The Falcon doesn't give us DSACK[1:0], however, it gives us an ST-style DTACK signal. We therefore have to identify accesses to the DSP and translate that DTACK signal into DSACK 10. All other calls to the ST bus are 16 bit so we normally translate it to 01.

_At all times we're speaking about the width of the physical port. The number of data lines connected between the 030 and whatever it's speaking to. This is not the same as byte, word or longword transfers -- they are handled in as many cycles as is needed and are not related to port width._

### The data strobes and caching

OK, I'd figured out the port size issue with Rev 2, but I'd missed one little thing: the CPU cache. When using a 16 or 32 bit port, the CPU expects all bytes to be populated around the address it's requesting, even if they're beyond the scope of the request.

Materially that means, for a 16 bit port, you only need to worry about UDS and LDS differences when [b]writing[/b]. Reading, you ask for both upper and lower bytes and the CPU reads both every time, even if it only really wants the upper (even) or lower (odd) byte, caching the other one.

That doesn't work with the DSP as it has no upper nor lower bytes (it has only one byte!). The GALs translate the UDS and LDS signals to tell the DSP if A0 is odd or even, so it's important that only _one_ of UDS and LDS are asserted when reading from the DSP. This applies equally to writes.

This was the reason EmuTOS-DSP would freeze on boot on the DFB1r2. It could never read an odd address from the DSP.

### XDTACK timing

The biggest issue, however, was caused by the GAL-generated XDTACK line.

As explained above, we don't have DSACK[1:0] passed through to us on the expansion port. Instead we get a 68000-like DTACK which is synthesised by the Falcon motherboard.

When accessing all the other peripherals and memory on the Falcon's bus, which is 16 bit, the COMBEL chip generates the DTACK signal which, in turn, gets translated to the (onboard processor's) DSACK1 signal. We do the same, we see XDTACK, we assert (our) DSACK1. Data strobe acknowledge, 16 bit port.

The DSP's 8 bit bus is handled differently, however. COMBEL doesn't generate DTACK, the GALs synthesise a custom DSACK0 (data strobe acknowledge, 8 bit port). This is also passed through to us on the expansion's DTACK line. We know we're addressing the DSP, so we can assert our own DSACK0 instead of DSACK1. Shouldn't be a problem? It is.