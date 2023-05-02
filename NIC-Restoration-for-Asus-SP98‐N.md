Board variant M5PA42 of the Asus SP98-N comes without the Intel SB82558B NIC populated. I checked various sources of information and pieced together the BOM.

-------------
# Resources

- Boardview Software: [BoardViewer](http://boardviewer.net)
- Boardview Files: [ASUS Motherboard SP98-N R1.02 Boardview](https://www.xwfix.com/asus-motherboard-sp98-n-r1-02-boardview/)

*The BOM file inside are simple text files, encoded in Traditional Chinese BIG-5. You can view them within a web browser.*

-------------
# BOM
## Through Hole
- RJ-45 - 0956223981
- LAN-LED - WP934SA/LILYLGD
- D5 - 1N5817
- X4 - ATS250B-E

## Chips
- U19 - SB82558B (the main NIC chip)
- U20 - SN74HCT14DR
- U21 - SN74HCT14DR
- U21A - SN74HC132DR
- U22 - M93C46-RMN3TP/K
- U34 - H1012NL
- U41 - LM393DT
- Q16 - BSS316NH6327XTSA1

## Passive (Imperial 0603 size unless specified otherwise)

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

-------------
# Component Map

<img src=https://github.com/jeffqchen/NLX-System-Resources/blob/main/Pics/nic/component_map.jpg>