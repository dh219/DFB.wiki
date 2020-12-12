## DSP access failing

Whilst the 48 and 40MHz modes on the Rev2 board are stable and able to pass most tests, the two big co-processors had problems.

The FPU is discussed [elsewhere](https://github.com/dh219/DFB/wiki/FPU), but the DSP was more enigmatic.

The symptom is that DSP-enabled programs lock up. The program becomes unresponsive although the pointer still moves and keypresses still register a beep.

I downloaded the [Falcon Developer's Kit](https://docs.dev-docs.org/htm/search.php?find=Falcon030+Developer%27s+Ki) which has some DSP example source. Ultimately the problem seems to happen when loading the LOD files. I needed to go deeper still.

Fortunately, [EmuTOS](https://emutos.sourceforge.io) had just recently added support for the DSP chip, so I could add some debugging to its source and try to track down the root cause. Interestingly, TOS404 would happily boot to desktop and allow me to run any non-DSP programs, else I would never have got this far. The new DSP-enabled EmuTOS, however, simply fails to get to the welcome screen.

So after debugging the booting up process, it turns out EmuTOS is sat waiting in a loop for a flag in the DSP interrupt control register (0xFFFFA200) to clear. There are only 8, single byte, memory addresses used for the the DSP, 0xFFFFA200 to 0xFFFFA207. I wrote a short program to dump these out at boot. Under TOS404, with DFBr2 disabled, these read `00 12 06 0f 00 00 00 00` whereas with it enabled these can read a number of things, but the most common is `48 7a 00 00 00 7a 00 00`: nonsense.

According to the Falcon schematics the GAL U44 decodes the chip select (XDSP_CS) and DSP data strobe (XDSP_DS). DFB issues a general address strobe (AS), upper and/or lower data strobes as required (UDS/LDS) and listens for the data transfer acknowledge (XDTACK) line.

Here is the result of probing these lines without my board:

![Good DSP access -- native](https://github.com/dh219/DFB/raw/main/wiki_resources/DSP_access_native.png)

The XDTACK (second) line is always high because this line is not normally driven if the onboard CPU is in use.

This looks like a normal bus cycle. The address strobe happens; the DSP data strobe happens; the DSP chip select happens and after a time DSACK (not shown here as this is onboard) fires and AS can be negated as data is captured from the bus.

Conversely, here is the result of two cycles with DFB enabled:

![DSP bus cycle strangeness](https://github.com/dh219/DFB/raw/main/wiki_resources/DSP_access_board_problem.png)

The data strobe line is behaving very strangely; the XDTACK (second line) seems to be OK the first time, but oscillates the second time, but in both instances it fires *very* early -- before the chip select line has been asserted.

This points to a logic problem generating XDTACK when accessing the DSP. It could be DFB will have to synthesise its own data transfer acknowledge and ignore the system-generated one when dealing with the DSP.

### Further investigation

I became suspicious of the appearance of a DSACK0 line from the DSP-handling GAL U44, so I probed the data lines as TOS404 access the DSP's control registers. As I feared, the outputs all appear on the upper data lines meaning an 8-bit data bus on the DSP. At this point I realised this was blindingly obvious on the schematic.

![DSP schematic](https://github.com/dh219/DFB/raw/main/wiki_resources/DSP_schematic.png)

Only 8 data lines (D16 to D8, or D31 to D24 on my board) are connected! 

This is a problem on the DFBr2 board as it isn't able to decode DSP access and indicate an 8 bit bus to the CPU. Revision 3 (on order as this is being researched) will be able to, but worryingly, looking at the schematic, the CPU's A0 line appears to be connected on the DSP and this is not a line passed through on the [Falcon's expansion connector](https://github.com/dh219/DFB/wiki/The-Falcon's-expansion-port). I'm not yet convinced this is a line that's synthesised for me by the Falcon's motherboard. Results of testing pin 16 of GAL [U62](https://github.com/dh219/DFB/raw/main/wiki_resources/U62.png) are confusing.

There must be a way around this as the CT60 handles it. One that'll have to be pushed back to Rev 3.
