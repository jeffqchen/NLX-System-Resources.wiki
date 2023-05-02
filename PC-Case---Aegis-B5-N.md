<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/b5n_bare.jpeg>

ElanVital Aegis B5-N NLX Form Factor PC case, also named Asus B5 Mini NLX desktop case by [Walmart](https://www.walmart.com/ip/535952821), is a very compact and nice-looking one. It has one floppy drive bay, one slimline CDROM drive bay on the outside, and one IDE drive mounting option on the inside.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/front_just.jpg width=800>

# Gotek/SD2IDE Combo Bay

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/floppy_sd_combo.jpg width=500>

Living in the present day, we obviously can't be bother by swapping real floppy disks or getting stuck with one spindle hard drive. There fore I created a Gotek/IDE2SD combo for the floppy drive bay.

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

Fix the Gotek PCB onto the drive bay tray with some M3 screws and nuts.

Shuck the SD card extender, fit the bare assembly into the tray. Slide the "SD Cover & Screen Support" over the top of the SD card extender.

Slide the faceplate onto the front of the tray. Slide the OLED screen into its slot between the faceplace and the screen support.

*Note the faceplace is not fixed. This is for tolerance purpose.*

# CDROM Adapter Board