## Bus Arbitration & DMA

The 030, like the 68K before it, can yield control over the computer's address and data buses to another chip. This is commonly to perform DMA operations. The Blitter, built into COMBEL on the Falcon, is an example of this.

Ownership of the buses is known as bus mastery. Potential bus masters must request permission to take over bus mastery and let the other potential bus masters know when they have been granted mastery and are asserting it. This is the process of bus arbitration.


#### Bus Arb Control Lines

Bus arbitration is carried out via three control lines. Bus request (BR), bus grant (BG) and bus grant acknowledge (BGK).

There is a hierarchy of potential bus masters on the Falcon. At the top is the onboard 68030 processor. This is the default bus master until arbitration says otherwise. Next is the the expansion port (where our board will sit). This is the 'high priority' option on the expansion port, and there's another later. After the high priority expansion port it's the DMA controller (for the floppy and SCSI). Then it's the sound recording system. After that the sound playback system. Next comes the blitter and finally at the bottom of the chain, the expansion port is included again with the lowest priority.

All these chips (and the expansion port) share the BR line and the BGK line in common. The BG line, on the other hand, is daisy chained through them all. The CPU issuing BG and first the expansion port seeing it, and either accepting it or passing it on down the chain. This continues all the way until the final stop, back at the expansion port.

This, by the way, is why the Falcon normally has a jumper on the smaller of the two internal expansion port headers -- it's passing on this CPU Bus Grant to the next in line.


#### Normal bus arbitration

Let's say the Blitter wants to perform some DMA. It shares BGK and BR with all the other bus master candidates. It first checks to see if BGK is held asserted (low). If not, it issues a bus request by driving the BR line low.

The onboard 030 sees the bus request and, after finishing any bus cycle it was working on, asserts bus grant (BG low). BG is not common but is a daisy chain. First the expansion port sees this grant signal (on the CPUBGI line). With the jumper in place this is passed on directly to the DMA controller. Since the DMA controller is not making a bus request itself, it also passes it on.

This carries on down the line until we reach the blitter, which is asserting BR. The blitter does not pass on the bus grant as it was expecting it, and instead acknowleges receipt by pulling the (shared) BGK line low. The blitter can now stop asserting BR and the CPU can now stop asserting BG.

The blitter is now free to access both the address and data lines as it wishes as it is now the acknowledged bus master. When the blitter completes its work, it simply releases BGK. The CPU picks up on this release of bus mastery and resumes normal operations.


#### DFB1's mode of operation

DFB1 works by first asserting the CPU's HALT line. This prevents the Falcon CPU from performing any bus operations itself (ie. booting up), but it will still perform bus arbitration duties.

DFB1 therefore monitors the BGK line and whenever its sees this is released (high), it makes a bus request itself. I've actually found the most reliable way to not interfere with normal DMA operations is to actually place DFB1 at the bottom of the bus mastery chain, so CPUBGI and CBUBGK are shorted on DFB1, as if the stock jumper were in place.

If DFB1 sees the (lowest priority) BG line asserted, DFB1 asserts BGK itself and releases its own on-board CPU to execute instructions.

#### DFB1 Internal Bus Arbitration

Of course nothign is quite that simple. On DFB1 there's a fully fledged CPU in its own right with its own expectation of ultimate bus mastery and which will only release the address and data buses when they have been properly requested and accepted.

DFB1's CPLD therefore independently negotiates bus arbitration between the external CPU and the Falcon's main CPU. In effect one of DFB1-BGK and Falcon-BGK are always asserted and often (ie. during DMA) both.

