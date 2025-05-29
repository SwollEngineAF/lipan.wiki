
<html>
<body>
<!--StartFragment--><html><head></head><body><h2>⚡ Wiring Guide: Arduino Uno + PCA9685 Servo Driver</h2>
<p>This wiki page documents the hardware wiring for connecting an Arduino Uno to a PCA9685 16-channel PWM servo driver. This setup is used for controlling multiple servo motors in the Lipan 2.0 robot platform.</p>
<hr>
<h3>🧠 Microcontroller Setup</h3>
<ul>
<li>
<p><strong>Board:</strong> Arduino Uno R3 (clone)</p>
</li>
<li>
<p><strong>Power Source:</strong> USB (for uploading code and logic power)</p>
</li>
<li>
<p><strong>Servo Power Source:</strong> External battery pack (connected to PCA9685 V+ and GND)</p>
</li>
</ul>
<hr>
<h3>🔌 PCA9685 to Arduino Connections</h3>

PCA9685 Pin | Arduino Connection | Function
-- | -- | --
VCC | 5V | Logic power
GND | GND | Shared ground
SDA | A4 | I2C data line
SCL | A5 | I2C clock line
V+ (Power) | Battery Positive | Servo power
V- (GND) | Battery Negative | Ground reference


<p><em>These must match your software configuration (e.g., <code inline="">pwm.setPWM(4, 0, value)</code>)</em></p>
<hr>
<h3>📦 Power Notes</h3>
<ul>
<li>
<p>Use a <strong>6V–7.4V</strong> battery pack for V+ to supply sufficient power to all servos.</p>
</li>
<li>
<p>DO NOT connect PCA9685 V+ directly to Arduino 5V pin — it cannot supply enough current.</p>
</li>
<li>
<p>The GND of Arduino, PCA9685, and battery <strong>must be connected</strong> to complete the circuit.</p>
</li>
</ul>
<hr>
<h3>🛠️ Debug Checklist</h3>
<ul>
<li>
<p><code inline="">pwm.begin()</code> is called in <code inline="">setup()</code>.</p>
</li>
<li>
<p>Servos jitter or not moving → check battery.</p>
</li>
<li>
<p>No servo response → check I2C wires (SDA/SCL).</p>
</li>
<li>
<p>Use a multimeter to check V+ and signal lines.</p>
</li>
</ul>
<hr>
<h3>🧰 Recommended Libraries</h3>
<ul>
<li>
<p><a href="https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library">Adafruit PWM Servo Driver Library</a></p>
</li>
</ul>
<p>Add this line to <code inline="">platformio.ini</code>:</p>
<pre><code>library = adafruit/Adafruit PWM Servo Driver Library@^2.4.1
</code></pre>
<hr>
<p>📍For actual Arduino code, refer to the <code inline="">arduino/Arm/src/main.cpp</code> in this repo.</p>
<hr>
<p><strong>Author:</strong> Syahiid Rasidi<br>
<strong>Project:</strong> Lipan 2.0 Robot Platform<br>
<strong>Last updated:</strong> 2025-05-29</p></body></html><!--EndFragment-->
</body>
</html>## ⚡ Wiring Guide: Arduino Uno + PCA9685 Servo Driver

This wiki page documents the hardware wiring for connecting an Arduino Uno to a PCA9685 16-channel PWM servo driver. This setup is used for controlling multiple servo motors in the Lipan 2.0 robot platform.

---

### 🧠 Microcontroller Setup

* **Board:** Arduino Uno R3 (clone)
* **Power Source:** USB (for uploading code and logic power)
* **Servo Power Source:** External battery pack (connected to PCA9685 V+ and GND)

---

### 🔌 PCA9685 to Arduino Connections

| PCA9685 Pin | Arduino Connection | Function         |
| ----------- | ------------------ | ---------------- |
| VCC         | 5V                 | Logic power      |
| GND         | GND                | Shared ground    |
| SDA         | A4                 | I2C data line    |
| SCL         | A5                 | I2C clock line   |
| V+ (Power)  | Battery Positive   | Servo power      |
| V- (GND)    | Battery Negative   | Ground reference |

✅ When wired correctly, the red "POWER" LED on the PCA9685 should light up.

---

### ⚙️ Servo Channel Mapping

| PCA9685 Channel | Servo Function          |
| --------------- | ----------------------- |
| PWM0            | Base Rotation           |
| PWM4            | Right Arm               |
| PWM11           | Left Arm                |
| PWM15           | Arm Extension / Gripper |

*These must match your software configuration (e.g., `pwm.setPWM(4, 0, value)`)*

---

### 📦 Power Notes

* Use a **6V–7.4V** battery pack for V+ to supply sufficient power to all servos.
* DO NOT connect PCA9685 V+ directly to Arduino 5V pin — it cannot supply enough current.
* The GND of Arduino, PCA9685, and battery **must be connected** to complete the circuit.

---

### 🛠️ Debug Checklist

* `pwm.begin()` is called in `setup()`.
* Servos jitter or not moving → check battery.
* No servo response → check I2C wires (SDA/SCL).
* Use a multimeter to check V+ and signal lines.

---

### 🧰 Recommended Libraries

* [[Adafruit PWM Servo Driver Library](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library)](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library)

Add this line to `platformio.ini`:

```
library = adafruit/Adafruit PWM Servo Driver Library@^2.4.1
```

---

📍For actual Arduino code, refer to the `arduino/Arm/src/main.cpp` in this repo.

---

**Author:** Syahiid Rasidi
**Project:** Lipan 2.0 Robot Platform
**Last updated:** 2025-05-29














































































