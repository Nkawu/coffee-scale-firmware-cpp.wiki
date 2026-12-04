## Electronics and power

| Qty | Part | Details |
| --- | --- | --- |
| 1 | EzSBC ESP32 Feather Breakout and Development Board | This board provides battery charging and voltage sensing. [Board details](https://ezsbc.shop/products/esp32-based-feather-breakout-and-development-board) |
| 1 | TAL221 straight-bar load cell, 500 g | Four-wire bridge. [Load-cell datasheet](https://cdn.sparkfun.com/assets/9/9/a/f/3/TAL221.pdf) |
| 1 | HX711 breakout | Single `VCC` version with `GND`, `DT` and `SCK`, plus channel A load-cell terminals. |
| 1 | 0.96-inch GME64128-11 OLED | Four-pin I²C module, SH1107 controller, 128 × 64 in landscape. Firmware uses address `0x3C`. |
| 2 | Normally open momentary tactile switches | Match the switch dimensions to the case recess. [Specified DigiKey switch](https://www.digikey.com/short/hmtw8f99) |
| 1 | 18650 Li-ion cell, 4.2 V full charge | The documented build uses a Samsung ICR18650-26J. Check that your cell fits the chosen holder. |
| 1 pair | 16 × 18.5 mm 18650 spring terminals | Fit the integrated holder in the 18650 base. |
| 1 | Matching two-pin battery JST plug with leads | Connects the holder to the Feather’s battery socket. Verify polarity at the board before plugging it in. |
| As needed | Insulated hookup wire | For the OLED, HX711, buttons and battery holder. |
| 1 | USB data cable | Fits the Feather’s USB connector and is used for flashing and charging. |
| 1 | 100 g reference weight | Required for [on-screen calibration](Operate-and-calibrate#on-screen-calibration). |

## Fasteners

| Qty | Part | Use |
| --- | --- | --- |
| 4 | M3 × 0.5 × 16 mm socket-head screws | Case and load-cell assembly. Dry-fit before final assembly. |
| 2 | M3 × 0.5 × 10 mm socket-head screws | Case and load-cell assembly. Check that each screw seats without bottoming out. |
| 2 | M3 brass heat-set inserts, 5 mm outside diameter × 4 mm long | For the platform designed for inserts. |
| 16–20 | M2.6 × 4 mm plastic self-tapping screws | Secure boards and hardware at the printed mounting points. |

[Printed parts](Printed-parts) · [Assembly and wiring](Assembly-and-wiring)
