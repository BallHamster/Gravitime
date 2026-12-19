# Gravitime

## Hello, and welcome to my project, Gravitime!
This is a wierd clock using magnets and pendulums to show the time.

### How it works
Gravitime uses a hidden mechanism under the watchface, that drags two magnets really close to the watchface, to attract two metal balls hanging from above.

<img src="images/Mechanism.png" alt="Mechanism" width="600">
*Bottom view*
<img src="images/Ball holder.png" alt="Ball holder" width="600">
*Ball holder*
<img src="images/stand.png" alt="Stand" width="600">
*Stand*

### Why I made it
I really enjoy both magnets, and pendulums soo...

### Crucial information:
- I used the following spline model to make "gear 20 teeth": "https://cults3d.com/en/3d-model/various/micro-servo-sg90-attachment-gear"

*Stl folder only contains files that need to be 3d printed. (Not the servos, bearings)
### Print settings
- Use your preferred printer's basic settings (Like: https://craftlayerindia.com/blogs/3d-printer-settings/best-pla-settings-for-3d-printing)
- Enable tree supports
- Split the base int two parts, the bottom and the top and glue it together. (or print it in one if your printer supports it)
- Print all other files as you wish, in batches or individually

### Assembly
*Assuming the base is already in one piece*
- Press fit the bearings and magnets into the arms
- Assemble the mechanic under the clock according to Assembly.step (After placing the servodistance keeping rod, slide the servo bridge on, and glue it to the base before attaching the hour hand)
- Assemble the top part also according to Assembly.step
- Cut two strings and glue it into the metal balls, just so it barely doesn't reach the surface of the clock
- tie the strings with the balls to the top rotating assembly

### Wiring and driving the servos
I've chosen an arduino r4 uno to power theese servos, as they can be wired directly to the arduinos pins.
- Wire the servos red and black to the arduino r4 uno's 5v (red) and gnd (gnd) pins.
- Wire the minute hand servo's data line (yellow) to arduino pin 10
- Wire the hour hand servo's data line (yellow) to arduino pin 11
- **Power the arduino using usb-c (at least 10W)**
- Upload the code in "software" to the arduino.

<img src="images/wiring 1.png" alt="wiring/schematic" width="600">
Simplified wiring guide.

### Information:
- Clock needs to be set to the correct time when starting, due to the fact that endless servos do not have an end position sensor.
- Software might need tweaks, guided in the software file.

## Onshape link
https://cad.onshape.com/documents/b683d5f55b404201be346fde/w/f1573c88cc16927f3c916434/e/e0e74863f766d278000a5b16?renderMode=0&uiState=6b087316b378dda2f0abfcb9

# BOM
| Item | Pcs | Link | Price for all needed parts/min order ($) |
|---|---:|---|---:|
| xiros® deep groove ball bearings xirodur® B180 | 4 | [Product](https://www.igus.eu/product/xiros_radial_B180_ES_B180?artnr=BB-623-B180-30-ES) | 10.32 |
| Feetech FS90R Micro Servo | 2 | [AliExpress](https://www.aliexpress.com/item/1005005648279271.html?) | 16.00 |
| Fishing line | 1(m) | [AliExpress](https://www.aliexpress.com/item/1005003191400871.html) | 1.00 |
| Magnetic balls | 2 | [Neomagnete](https://www.neomagnete.de/en/set-2pcs-d7mm-n35-neodym-sphere-magnet-with-blind-hole-nicuni-set) | 2.10 |
| Magnets | 2 | [AliExpress](https://www.aliexpress.com/item/1005010074354710.html) | 3.50 |
| Printing material | 500g | [Allegro](https://allegro.hu/termek/pla-filament-plastspaw-1-75-mm-500-g-fekete-e31ef9bb-e80e-45c3-bfd9-a69e4770905e?) | 3.68 |
| Total printing cost excluding material (wear, electricity) | 1 | -- | 0.78 |
| Arduino r4 minima plus | 1 | [Hestore](https://www.hestore.hu/prod_10044875.html?) | 12.90 |
|  |  | **Total cost** | **50.73** |
