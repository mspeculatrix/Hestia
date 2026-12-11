# Issues with proximity sensors

Two things explain those readings: **unpowered multimeter measurements across semiconductor junctions are misleading**, and **the E18-D80NK exists in multiple internal PCB revisions** (some with an internal pull-up, some strictly open-collector).

---

## 1. Why the Unpowered Resistance Readings Differ

* **True open-collector vs. built-in pull-up:** While the E18-D80NK is nominally an NPN open-collector sensor, many generic clones omit the internal pull-up resistor entirely (requiring an external pull-up to set the logic-high level), whereas other batches—including the `-N` revision—include an internal pull-up resistor (commonly 1 kΩ to 10 kΩ).
* **Semiconductor junctions fool an ohmmeter:** Measuring between `OUT` and `VCC` on an unpowered board sends the multimeter's test voltage through the output NPN transistor's collector-substrate diode, the status LED/resistor path, and the internal regulator/protection diodes. Depending on probe polarity, meter test voltage, and which clone PCB is inside the housing, one unit reads a real internal pull-up (~6.8 kΩ) while a true open-collector unit reads only reverse-biased junction leakage (~1.7 MΩ).

## 2. Why the 18 kΩ Pulldown Failed

Using a pulldown resistor to form a voltage divider against an internal pull-up only works when the pull-up value is known and fixed:

* **On the 6.8 kΩ unit:** A 6.8 kΩ internal pull-up to 5 V paired with your 18 kΩ pulldown divides 5 V down to $5\text{ V} \times \frac{18}{6.8 + 18} \approx 3.63\text{ V}$ (close enough to 3.3 V logic thresholds to appear to work, though slightly above 3.3 V).
* **On the 1.7 MΩ (true open-collector) unit:** Because there is no internal pull-up, your 18 kΩ pulldown holds the line permanently near 0 V—or lets coupled switching noise from the sensor's modulated IR emitter float the high-impedance node around the switching threshold, producing spurious triggers.

## 3. Using a 3.3 V-Powered `74LVC14`

A `74LVC14` (Schmitt-trigger inverter) powered at **3.3 V** is a clean, reliable solution here because LVC inputs are **5 V-tolerant** even when $V_{CC} = 3.3\text{ V}$:

1 **Add an external pull-up to 3.3 V:** Connect a **4.7 kΩ or 10 kΩ pull-up resistor from `OUT` to 3.3 V**.

If the sensor is a true open-collector variant, `OUT` swings cleanly between 0 V and 3.3 V.

If the sensor has an internal 6.8 kΩ–10 kΩ pull-up to 5 V, the two pull-ups form a Thévenin equivalent between 3.3 V and 5 V, resting around **4.0 V–4.3 V**—well within the `74LVC14`'s 5.5 V max input rating and safely isolated from your 3.3 V MCU GPIO.

2 **Optional noise filtering:** Because E18-D80NK sensors chop their IR LED at ~38 kHz, placing a small **10 nF–100 nF capacitor** from the `74LVC14` input to GND suppresses supply/switching hash before the Schmitt trigger squares up the edge.

If you want to review basic wiring and adjustment of the sensor, see this [E18-D80NK infrared sensor tutorial](https://www.youtube.com/watch?v=elTxfBJmz5E) for a quick walkthrough of the three-wire connections and range potentiometer.

## MY DESIGN

Here is a breakdown of why every configuration of sensor type and jumper setting works safely with this topology:

---

### 1. Case-by-Case Safety & Logic Check

#### **Jumper set to 3.3 V**

* **Open-collector sensor (no internal pull-up):** Your board's pull-up to 3.3 V sets the idle high state to **3.3 V**. When triggered, the sensor pulls the line to **~0.1 V–0.2 V**.
* **Sensor with internal pull-up (to sensor $V_{CC} = 3.3\text{ V}$):** Both pull-ups reference 3.3 V in parallel, giving a crisp **3.3 V** high state and slightly faster rise times.
* **Push-pull sensor (powered at 3.3 V):** The sensor actively drives **0 V to 3.3 V**. Your pull-up resistor to 3.3 V is completely benign—when the sensor drives high, there is 0 V across the resistor; when it drives low, it sinks a negligible current ($3.3\text{ V} / R_{\text{pullup}}$, e.g., $0.33\text{ mA}$ for $10\text{ k}\Omega$).

#### **Jumper set to 5 V**

* **Open-collector sensor (no internal pull-up):** Your board's pull-up to 3.3 V holds the line at **3.3 V**. The sensor never exposes the signal line to 5 V.
* **Sensor with internal pull-up (to sensor $V_{CC} = 5\text{ V}$):** Your pull-up to 3.3 V and the sensor's internal pull-up to 5 V form a voltage divider between the two rails, sitting around **3.8 V–4.3 V** (depending on the internal pull-up value). Because the `74LVC14` is powered at 3.3 V and has **5 V-tolerant inputs** (rated up to 5.5 V regardless of $V_{CC}$), this is completely safe and prevents any current from back-feeding into your 3.3 V rail (unlike an MCU pin with internal ESD clamping diodes to 3.3 V).
* **Push-pull sensor (powered at 5 V):** The sensor drives **5 V** into the `74LVC14` input. Across a $10\text{ k}\Omega$ pull-up to 3.3 V, only $(5\text{ V} - 3.3\text{ V}) / 10\text{ k}\Omega = 0.17\text{ mA}$ flows back into the 3.3 V rail—completely harmless to any standard 3.3 V regulator.

---

### 2. Practical Design Notes for Your PCB

* **Choose a 10 kΩ pull-up (rather than 4.7 kΩ):** If someone plugs in a 5 V push-pull sensor or a sensor with a strong internal pull-up (like 1 kΩ–4.7 kΩ), a **10 kΩ** pull-up on your PCB keeps back-current into your 3.3 V rail under ~0.17 mA while still providing plenty of pull-up strength for open-collector sensors (including the E18-D80NK).
* **RC time constant with the filter capacitor:** With a 10 kΩ pull-up and a **10 nF** capacitor, the rise time constant is $\tau = R \times C = 10\text{ k}\Omega \times 10\text{ nF} = 100\text{ }\mu\text{s}$ (filtering out noise above ~1.6 kHz while easily passing mechanical/IR proximity events). Avoid going much above 47 nF–100 nF if you ever plan to use faster sensors (like rotary encoders or hall-effect tachometers) on the same header.
* **Add a series resistor for extra fault protection (optional):** Placing a small **1 kΩ series resistor** between the connector/filter node and the `74LVC14` input pin protects the buffer against accidental shorts to higher voltages or ESD transients without affecting logic thresholds (since LVC input leakage is $< 1\text{ }\mu\text{A}$).
* **Pinout silkscreen warning:** Since you have a 3.3 V / 5 V power jumper on the header, mark the jumper setting clearly on the silkscreen—the `74LVC14` protects your MCU's GPIO from 5 V signals, though plugging a 3.3 V-only sensor in while the jumper is on 5 V could still damage the sensor itself.

## TO TEST

Verify an uncertain variant with a multimeter

* Disconnect the signal from the Arduino input.
* Power the sensor using the documented supply and connect grounds.
* Measure the output with no object present.
* Measure it again with a suitable object inside the adjusted threshold.

A driven output should switch between defined voltage levels. An open-collector output may float when inactive, which indicates the need for a pull-up. This test also helps identify swapped power, ground, and signal wires before code becomes the suspected problem.

Resistance measurements with sensors unpowered

| Side  | Pos probe on +V | Pos probe on Sig |
|-------|:---------------:|:----------------:|
| RIGHT |     1.43 MΩ     |      1.8 MΩ      |
| LEFT  |     6.36 kΩ     |     11.4 kΩ      |
