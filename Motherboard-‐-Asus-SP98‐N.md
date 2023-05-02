<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/asus_sp98n.jpg width=600>

The Asus SP98-N is an NLX form factor motherboard. This motherboard is still available on eBay as of now.

-----------
# Online Resources

Luckily, Asus still has all the possible downloads you would need on their [Official Support Page](https://www.asus.com/supportonly/SP98-N/HelpDesk/).

There is also some extra resources regarding this motherboard on [The Retro Web](https://theretroweb.com/motherboards/s/asus-sp98-n).

-----------
# My Findings

After playing with this motherboard for a while, I have gathered some findings regarding using this motherboard.

## BIOS Choice

Before anything, you should update the BIOS. I highly recommend using the [Patched 4.51PG 0109n-5 version](https://theretroweb.com/motherboards/s/asus-sp98-n#downloads), since it offers a lot of fixes and upgrades, such as new CPU support, as well as larger IDE hard disk support.

Flashing from DOS is a bit tricky, as none of the awdflash versions I found online could flash this BIOS. I ended up using UniFlash and it did agree to work - to an extent - and bricked my motherboard. It could be due to the fact I was running a non-standard FSB and flashed the BIOS from my IDE device. But there was no way to tell exactly.

But luckily -

### Flashing with a chip programmer
The BIOS chip is a Winbond W29EE011-15 EEPROM. It's very common and should be widely supported by all the programmers.

Flashing this chip is as simple as loading the image with all the default settings, and flash it in. There's no need to erase the chip before flashing.

## CPU Support

This motherboard supports socket 7 and super socket 7 CPUs. This means you could go all the way up to AMD K6-3.

However, due to the FSB being capped at 83.3MHz, and the CXT core capped at 6x (replacing 2x), the highest clock you can get will be 83.3 * 6 = ~500MHz.

This motherboard also has a Vcore floor at 2.1V. This is 0.1V higher than what AMD K6-2 wants, but shouldn't have any significant ill effect.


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

*This was due to the fact that the onboard IDE controller (and potentially other PCI devices) could not function properly at 41.7MHz.*

<img src="https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/motherboard/jumper_frequency.jpg">

- CPU Vcore: 2.1V
  - VID0 [1-2]
  - VID1 [2-3]
  - VID2 [2-3]
  - VID3 [2-3]

<img src="https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/motherboard/jumper_vcore.jpg">

## Disable Onboard L2 Cache

When using a non-standard FSB like 83.3MHz, I have noticed the onboard L2 cache will not function properly, and will throw out all kinds of messy errors, rendering the computer non-functional.

Simply disable the onboard L2 cache by going into the BIOS.
- [BIOS Features Setup] > [External Cache] > [Disabled]

This will have a performance impact on CPUs without built-in L2 cache, such as the K6-2. This is why I chose the K6-2+ instead for my setup.

## Realistic RAM Throughput

Despite the bold claim from the user manual, I could never achieve the claimed 528MB/s data transfer rate with SDRAM. The actual numbers I received was around 130MB/s to 140MB/s. And there's a big gotcha in order to get this speed instead of being stuck at 33MB/s...

## Do NOT Use The Integrated SiS 5598 Video Chip

As soon as you enable the integrated SiS graphics chip, your memory performance will be slashed to less than 1/3 of what it should be. This very badly impacts the performance of the computer to a degree that it's close to unusable. Audio playback will constantly stutter, screen animation will become sluggish, and game performance will be out of the window.

Use a standalone PCI-based video card when possible, and make sure you disable the onboard video chip with the jumpers onboard.

*Do not believe in the manual, which claims the motherboard would recognize the external video card and disable the onboard one - it only worked in BIOS, but Windows can still see the SiS chip.*

<img src="https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/motherboard/jumper_disable_vga.jpg">

## Boot-Loop Due To USB Devices

Some USB devices can cause the computer to boot-loop right after POST. If your computer is stuck in a boot loop, try removing any USB device first.

## CDROM Adapter Board

<img src="https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/motherboard/cdrom_pins.jpg" width=600>

This motherboard uses a proprietary 2mm-pitched, 50-1 pin CDROM connector. It requires a special cable to connect to a slimline JAE-50 IDE CDROM drive. If yours is missing, I have created a solution.

<img src="https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/motherboard/cdrom_adapter.jpg" width=600>

## Missing Onboard Network Adapter

<img src="https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/motherboard/missing_nic.jpg" width=600>

Some variants of this motherboard might come without the onboard Intel 10/100M ethernet controller (such as board variant M5PA42).

Due to the limited number of PCI slots available on this system, I chose to go out of my way and populate the missing components and restore the missing ethernet controller. The effort was a success.