## Assemble the enclosure

<img src="images/scale_internals.jpg" width="520" alt="Open scale enclosure showing the Feather, HX711, empty 18650 holder, tactile switches and detached OLED panel">

The Feather sits above the HX711 on the left, and the 18650 holder is on the right. The two tactile switches sit behind the OLED front panel, shown pulled away from the base. The twisted four-wire lead runs to the load cell on the weighing platform.

1. Dry-fit the parts from [Printed parts](Printed-parts). Check USB access and that the front panel slots into the base with the display and wiring in place.
2. Fit the heat-set inserts in the platform if using the insert-style print. Fix one end of the TAL221 to the base and the other to the platform. The center of the load cell must be free to flex. Check that the platform never rubs the enclosure and that the load-cell cable has enough slack for movement.
3. Mount the Feather and HX711 in the base. Fit the OLED and both switches behind the front panel. If a plunger binds, lightly sand the opening and test it again until the switch releases freely.
4. Fit the 18650 spring terminals and run their leads to the matching JST plug. Leave the cell out and USB disconnected while wiring. Route wires so they cannot pinch when the front panel or platform goes on.

## Wire the electronics

![Wiring diagram for the ESP32 Feather, OLED, HX711, TAL221, buttons and 18650 holder](images/scale-wiring.png)

| Feather connection | Goes to |
| --- | --- |
| V3 (regulated 3.3 V) | HX711 `VCC`, OLED `VCC` and one contact of each switch |
| GND | HX711 `GND` and OLED `GND` |
| GPIO14 | HX711 `DT` |
| GPIO13 | HX711 `SCK` |
| GPIO23 | OLED `SDA` |
| GPIO22 | OLED `SCL` |
| GPIO27 | Other contact of the left switch |
| GPIO15 | Other contact of the right switch |
| Battery JST `+` and `−` | 18650 holder positive and negative, respectively |

The normally open switches connect their GPIO to V3 when pressed. The firmware enables ESP32 internal pull-downs. The Feather already contains the battery sense divider. [Firmware pin map](https://github.com/Nkawu/coffee-scale-firmware-cpp/blob/main/include/scale/board.hpp)

| HX711 terminal | TAL221 wire |
| --- | --- |
| E+ | Red, excitation positive |
| E− | Black, excitation negative |
| A− | White, signal negative |
| A+ | Green, signal positive |
| B− and B+ | Leave open |

The load-cell colors in the diagram are for the documented TAL221. For a replacement with different colors, map the excitation and signal leads using that cell’s documentation.

## Check before closing the case

1. Check for solder bridges and verify polarity at the JST plug against the Feather socket. JST battery leads are available in both polarities. The diagram identifies contacts by function.
2. Leave the platform unloaded. Connect the Feather over USB and [flash the firmware](Flash-the-firmware).
3. Verify the display, a reference load and both buttons, then disconnect USB. Install the cell with the verified polarity. Check that the scale wakes and weighs on battery power.
4. Close the enclosure and repeat the unloaded and reference-weight checks. Calibrate with the scale fully assembled.

[Flash the firmware](Flash-the-firmware) · [Operate and calibrate](Operate-and-calibrate)
