Board variant M5PA42 of the Asus SP98-N comes without the Intel SB82558B NIC populated. I checked various sources of information and pieced together the BOM.

-------------
# Prerequisites & Warning

You need proper equipments and solid soldering skills to pull this one off. Don't bite what you can't chew.
- Soldering iron with precise temperature control
- Hot air rework station
- Soldering supplies (solder, flux, soldering wick, etc)
- EEPROM programmer (Optional)

-------------
# Resources

- Boardview Software: [BoardViewer](http://boardviewer.net)
- Boardview Files: [ASUS Motherboard SP98-N R1.02 Boardview](https://www.xwfix.com/asus-motherboard-sp98-n-r1-02-boardview/)

*The BOM file inside are simple text files, encoded in Traditional Chinese BIG-5. You can view them within a web browser.*

-------------
# BOM

## Chips
- U19 - SB82558B (the main NIC chip)
- U20 - SN74HCT14DR
- U21 - SN74HCT14DR
- U21A - SN74HC132DR
- U22 - M93C46-RMN3TP/K
- U34 - H1012NL
- U41 - LM393DT
- Q16 - BSS316NH6327XTSA1

## Passive Components

All imperial 0603 size unless specified otherwise.

### Resistors
- R86 - 1K Ohm
- R88 - 10K Ohm
- R95 - 100K Ohm
- R97 - 634 Ohm, 1%
- R98 - 768 Ohm, 1%
- R99, R101, R102, R103 - 50 Ohm, 1%
- R100 - 220 Ohm
- R171, R172, R173, R174 - 75 Ohm
- R189, R190, R191 - 330 Ohm (Imperial 0805 Size)
- R200 - 2.2K Ohm
- R201, R207 - 100K Ohm
- R202, R204, R205, R206 - 10K Ohm
- R203 - 8.2K Ohm
- R208 - 1K Ohm
- R209 - 22 Ohm

### Capacitors
- C57 - 100pF 50V
- C58 - 12pF 50V
- C59, C60 - 1nF 50V
- C155, C156, C157, C158 - 47pF 50V
- C192, C193 - 22pF 50V
- C159, C190, CB63, CB64, CB65, CB78, CB92, CB98, CB99, CB100, CB101, CB116, CB193 - 0.1uF 25V

## Through Hole Components
- RJ-45 - 0956223981
- LAN-LED - WP934SA/LILYLGD
- D5 - 1N5817
- X4 - ATS250B-E

-------------
# Preparing The Components

## U19 - SB82558B

The NIC chip. There's only one seller on eBay that sells it right now, and they are not responding. I instead bought an Intel SL2P4 10/100M Ethernet Adapter and harvested the main chip from it. Keyword for search should include Intel 10/100 Ethernet, sb82558b, SL2P4.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/nic/SL2P4.jpg width=600>

## U22 - M93C46-RMN3TP/K
This is the EEPROM storing the MAC address and hardware configuration info. You can simply transfer the chip from the NIC to your motherboard, or de-solder it from the NIC, dump the content, and program it into the new chip you bought.

If you want to modify the MAC address during this step, there are some rules that you need to adhere to. Basically all double bytes added together plus the last double-byte checksum should equal BABAh, throwing away the carry-over. You can easily find documentations from Intel regarding the rules of this EEPROM.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/nic/eeprom.jpg width=600>

-------------
# Component Map

This is the component map for your reference.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/nic/component_map.jpg>

-------------
# Next Steps

You will need new opening for the RJ-45 port and the LED array. I opted to create a 3D-printed bracket since the original bracket was made of stainless steel and supposedly difficult to cut through.

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/back_just.jpg width=600>