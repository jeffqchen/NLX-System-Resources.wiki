# Gotek/SD2IDE Combo Bay

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/floppy_sd_combo.jpg width=500>

Living in the present day, we obviously can't be bother by juggling real floppy disks or getting stuck with only one spindle hard drive. There fore I created a Gotek/IDE2SD combo for the floppy drive bay.

## Gotek

<img src=>

Necessary parts:
- Gotek (preferably SFR1M44-FU) with the most common PCB design.
- 0.91" OLED screen
- SD2IDE adapter
- SD card extender (full size to full size)
- M3 screws and nuts - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Parts/M2%20M3%20Hex%20Screw%20%26%20Nut/info.md)
- 3D Printed parts - [Link](https://github.com/jeffqchen/NLX-System-Resources/tree/main/3dprint/nlx_floppy_combo)

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/gotek_sfr1m44-fu.jpg height=400>
<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/gotek_pcb.jpg height=400>

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/oled.jpg width=500>

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/sd2ide.jpg width=300>
<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/sd_extender.jpg width=300>

Flash the Gotek with [FlashFloppy](https://github.com/keirf/flashfloppy), then replace the stock sectioned display with an OLED display.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/floppy_combo_assembly_1.jpg width=600>

Shuck the SD card extender, fit the bare assembly into the "SD Cover & Screen Support". Run the ribbon cable of the extender through the slot on the tray to the bottom, then come back up near the rear end through another opening, and then go through the opening on the back. This is to avoid some conflict against the Gotek screws. Slide the "SD Cover & Screen Support" with the extender inside it onto the rails on the bottom tray.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/floppy_combo_assembly_2.jpg width=600>

Slide the faceplate onto the front of the tray. Slide the OLED screen into its slot between the faceplace and the screen support.

*Note the faceplace is not fixed. This is for tolerance purpose.*

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/floppy_combo_assembly_3.jpg width=600>

Fit the buttons onto the faceplate. Place the Gotek PCB onto the drive bay, make sure the buttons are lined up with the printed buttons.

Fix the PCB to the bottom tray with some M3 screws and nuts. Make sure the SD card extender ribbon cable is out of the way.

Fix this entire assembly into the floppy drive slot of the metal cage with M2 screws and nuts.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/floppy_sd_combo_naked.jpg width=600>

Flip over the metal cage, fix the "SD IDE Mount" to the bottom with some M3 screws and nuts.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/case/sd2ide_bracket.jpg width=600>

Connect an IDE cable to the SD2IDE adapter. Connect a floppy drive cable to the back of the Gotek. Connect power from the PSU to the devices.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/sd2ide_bracket.jpg width=600>


# CDROM Adapter Board

The CDROM 