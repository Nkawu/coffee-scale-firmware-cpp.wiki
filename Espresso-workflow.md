Use the Bluetooth scale to weigh your dose, set a target yield, and record the shot as you pull it.

## Weigh the dose

1. With the platform empty, press the **right** button to wake the scale. Wait for the display to settle at zero.
2. Put an empty dosing cup on the scale and tap **right** to tare. Weigh the beans.
3. Put the empty portafilter on the scale and tare it. Grind the beans into the portafilter or transfer the grounds from your grinder cup. Return the filled portafilter to the scale, adjust the dose as needed, and leave it there to read the dose into the app.

## Set up the shot

1. Open the web app in a browser with Web Bluetooth enabled. On iPhone or iPad, use Bluefy. Tap **Connect to Scale** and select **mpy-coffee**. [Hosted coffee scale app](https://coffee.beeb.li/) · [Bluetooth setup](Operate-and-calibrate#bluetooth-app)
2. In **Settings**, tap **Read** next to **Coffee weight** while the filled portafilter is still on the scale. You can also enter the dose in grams.
3. Set **Target ratio** to the desired yield divided by the dose. For example, enter **2** for a 1-to-2 ratio. With an 18 g dose, the target is 36 g of espresso.
4. Set **Total time** to the target shot time, including any pre-infusion you want counted. **Pre-infusion time** is the amount of time the app adds when it detects flow. Set it to **0** if you want the chart to time from the first detectable flow. [App settings and timing](https://github.com/beeb/coffee-scale-app#settings)

## Pull and record the shot

1. Lock the portafilter into the machine. Place the scale under the spouts, put your serving cup on the platform, and tap **right** to tare.
2. When the reading is near zero, tap **Start Recording**, then start the espresso machine. The app starts plotting when the reading exceeds **0.5 g**, with the timer starting at the pre-infusion offset you set. [App recording logic](https://github.com/beeb/coffee-scale-app/blob/main/src/lib/scale.svelte.ts)
3. Watch the yield on the OLED or use the app’s gray reference curve to track progress. Stop the extraction when you reach your target yield.
4. Lift the cup to end recording automatically. If you leave the cup on the scale, tap **Stop Recording** in the app.

Adapted from the [MicroPython README’s espresso workflow](https://github.com/Nkawu/coffee-scale-firmware/blob/77aa4745ae4424064c1deb1204870420c0748b0c/README.md#modified-espresso-workflow). See [Operate and calibrate](Operate-and-calibrate) for scale controls and the 100 g calibration procedure.
