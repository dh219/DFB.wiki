## The Falcon's Expansion Port versus the 68030

There was a significant change between the control lines used by the 16 bit 68000 (as found on ST machines) and the 68020 which transitioned to 32 bit. Notably UDS and LDS (upper and lower data strobes) were replaced with DS, a byte-level address line (A0) and two SIZE lines. DTACK was replaced with DSACK0&1. And VPA, VMA and E have been dropped in favour of new STERM and AVEC lines.

I'm trying to fit an 030 onto a computer that has an onboard 030. Should be straight forward, yes?

No. Of course not.

Atari for some reason decided that the Falcon's ONLY expansion port should, firstly, not actually be a direct 1:1 exposure of the CPU's pinout, but secondly they elected to emulate the interface the old 68000 would use whilst simultaneously leaving out some pins and bringing in some of the new ones.

So a Falcon expansion is always going to have a lot of glue logic to speak to the Falcon's on-board translation logic, _even if it's using the same processor_!

The Falcons bus contains:
* 23 Address pins (A1 - A23). 68000 style. No A0 or A24-31 lines;
* 16 data pins. 68000 style, no lines from the lower 16;
* AS, UDS, LDS, DTACK, RW, FC0-2, IPL0-2, BR, BG, BGK, HALT, RST, BERR. All 68000 pins, although many are shared with the 68030;
* Some bonus pins that are not of relevance to us like the high-priority bus grant, interrupt flags, interrupt acknowledge, 500kHz clock and and expand line (used for slow responses from client hardware);
* VCC and GND;
* the system clock;

Crucially, it *does not* contain AVEC (030 or VPA (68k) needed for auto-vectored interrupts!

### To synthesise

* UDS (outbound)
* LDS (outbound)
* DSACK0 (inbound)
* DSACK1 (inbound)
* AVEC (inbound)

Additionally, since asserting HALT is not enough to take over the machine, and the BGK line is bidirectional, we need to think about bus arbitration in a situation where there are always two bus arbitration masters in play.
