## Weighing

<img src="images/scale-oled-layout.png" width="320" alt="OLED with weight, Bluetooth indicator, stability, battery bars, voltage, percentage, L HOLD SLEEP and TARE R">

| Action | Control |
| --- | --- |
| Wake | With the platform empty, press **right** and release. Wait for startup tare before adding a load. |
| Tare | With the scale awake, tap **right**. For example, set an empty cup on the platform, tare, then add the coffee. |
| Sleep | Hold **left** for about one second until the OLED goes dark. |
| Calibrate | From the weighing screen, hold **right** for about two seconds and release. Start with an empty platform. |

`STABLE` indicates a settled weight. The battery bars, voltage and percentage are shown when battery data is available. The percentage is estimated from cell voltage. Charge the installed cell using the Feather’s USB port and onboard charger.

## Bluetooth app

1. Wake the scale and wait for a weight reading.
2. Open the hosted app in a browser with Web Bluetooth. Bluefy is the tested option on iPhone and iPad. [Hosted coffee scale app](https://coffee.beeb.li/)
3. Use the app’s Bluetooth connection control and select **mpy-coffee**. The app and OLED should show the same weight. The Bluetooth rune appears while the scale is advertising or connected.
4. To follow an extraction in the app, tare with the empty cup on the platform. Set your dose and target ratio in the app, then start recording at zero. The app starts timing as espresso enters the cup. [Original app workflow](https://github.com/beeb/coffee-scale-app#workflow)
5. Reconnect from the app after waking the scale or leaving calibration if the browser has dropped its connection.

## On-screen calibration

Use a 100 g reference weight and a firm, level surface. Start awake, with the platform empty and the normal weighing screen visible. If it shows `PRESS TARE`, tap **right** before entering calibration. Hold **right** for two seconds, then release.

### 1. Capture the empty platform

<img src="images/calibration-01-empty.png" width="256" alt="EMPTY PLATFORM, R SAMPLE, L EXIT">

At **EMPTY PLATFORM**, leave the platform empty and tap **right** once for **R SAMPLE**.

### 2. Place the 100 g weight

<img src="images/calibration-02-reference.png" width="256" alt="PLACE 100 G, R SAMPLE, L EXIT">

At **PLACE 100 G**, center the reference weight, let it settle, then tap **right** once.

### 3. Remove the weight

<img src="images/calibration-03-remove.png" width="256" alt="REMOVE WEIGHT, R SAMPLE, L EXIT">

At **REMOVE WEIGHT**, lift the weight completely off. When the platform is steady, tap **right** once to check zero again.

### 4. Put the weight back

<img src="images/calibration-04-replace.png" width="256" alt="REPLACE 100 G, R SAMPLE, L EXIT">

At **REPLACE 100 G**, center the same reference, let it settle and tap **right** once.

### 5. Save

<img src="images/calibration-05-save.png" width="256" alt="REPEAT CHECK PASSED, 100.00 g, R SAVE, L CANCEL">

At **REPEAT CHECK PASSED**, tap **right** for **R SAVE** or **left** for **L CANCEL**. You can leave the weight in place while saving. The saved calibration survives restarts.

Wait for each new prompt before moving the weight. At `UNSTABLE - RETRY`, let the platform settle and tap **right** again. If `CHECK 100 G WEIGHT` persists, tap **left** to exit and restart with an empty platform and the correct reference. If `BATTERY ADC` opens, tap **right** to return to calibration. A long right press within calibration opens that diagnostic screen.

[Assembly and wiring](Assembly-and-wiring) · [Firmware README](https://github.com/Nkawu/coffee-scale-firmware-cpp#on-screen-calibration)
