## Third Development Card

Rev3

![Rev3 Kicad render](https://github.com/dh219/DFB/raw/main/wiki_resources/rev3_kicad.png)


Rev3 includes a switch to the Xilinx ecosystem, for bigger, still manufactured, CPLDs and an introduction of SDRAM and Flash ROM.

I also added considerably more capacitors for the CPLD and CPUs plus a dual clock-mutliplier/crystal footprint and full-width address decoding on the CPLD. Full 32 bit level shifting for the data bus interfaces to the RAM.

Five status LEDs are added for the pure opulent indulgence of things. There are still eleven test pins remaining for bodging.

### The first truly working board

![DFB1r3 running at 50MHz](https://github.com/dh219/DFB/raw/main/wiki_resources/DFB1r3_working.jpeg)

After a lot of firmware development DFB1r3 has achieved:

* 16MHz mode
* 50MHz mode
* 128MB AltRAM
* [DSP working](https://github.com/dh219/DFB/wiki/DSP)
* Onboard [FPU](https://github.com/dh219/DFB/wiki/FPU) supported
* Software-flashable 16-bit fast ROM
* 'Stock' mode, where all but the flash is disabled and the Falcon runs with on-board resources only

The board is, however, too large to fit in the case with the PSU or top shielding in place. This is because almost all signals are broken out for testing and development.

The [clock](https://github.com/dh219/DFB/wiki/Clocks) lines have needed some bodge wires to insert some in-series termination and I completely forgot the STERM line! I experimented with a PLL clock-multiplier instead of a crystal oscillator too, but I wasn't happy with the results.

Revision 4, therefore, will look to fit with the stock PSU in place, provide inline termination for all clock lines, actually connect up STERM(!) and remove the PLL.

I'll also look to improve wiring of the SDRAM to reduce CPLD usage (the current 288 macrocell one is very expensive), possibly investigate splitting logic across two, lower cost CPLDs and look into providing an onboard FPU as well. Experiments for the latter are underway with a rev3 'hat'...

![Experimental PLCC FPU 'hat' for the DFB1r3](https://github.com/dh219/DFB/raw/main/wiki_resources/FPU_hat_render.png)