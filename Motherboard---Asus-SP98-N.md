The Asus SP98-N is an NLX form factor motherboard. This motherboard is still available on eBay as of now.

-----------
# Online Resources

Luckily, Asus still has all the possible downloads you would need on their [Official Support Page](https://www.asus.com/supportonly/SP98-N/HelpDesk/).

There is also some extra resources regarding this motherboard on [The Retro Web](https://theretroweb.com/motherboards/s/asus-sp98-n).

-----------
# My Findings

After playing with this motherboard for a while, I have gathered some findings regarding using this motherboard.

## CPU Support

This motherboard supports socket 7 and super socket 7 CPUs. This means you could go all the way up to AMD K6-3.

However, due to the FSB being capped at 83.3MHz, and the CXT core capped at 6x (replacing 2x), the highest clock you can get will be 83.3 * 6 = ~500MHz.

This motherboard also has a Vcore floor at 2.1V. This is 0.1V higher than AMD K6-2, but shouldn't have any significant ill effect.

In my case for an AMD K6-2+ 500MHz:
- BUS Frequency Multiplier: 2x (replaced by 6x thanks to the CXT core):
  - BF0 [2-3]
  - BF1 [1-2]
  - BF2 [1-2]

- CPU External Clock Frequency: 83.3MHz
  - FS0 [2-3]
  - FS1 [1-2]
  - FS2 [1-2]

- PCI Frequency Selection: Asynchronous PCI (32MHz)
  - FS3 [2-3]

*This was due to the fact that the onboard IDE controller (and potentially other PCI devices) could not function properly at 83MHz.*

- CPU Vcore: 2.1V
  - VID0 [1-2]
  - VID1 [2-3]
  - VID2 [2-3]
  - VID3 [2-3]