<h2>Battery / Adapter Selection Calculation</h2>

<p><b>Components Used</b></p>

<p>5 × 60 RPM DC Motors = 5 × 0.30 A = 1.50 A</p>

<p>ESP32 = 0.25 A</p>

<p>L298N Motor Driver = 0.05 A</p>

<p>9V Water Pump = 0.50 A</p>

<p><b>Total Current Required</b></p>

<p>I = 1.50 + 0.25 + 0.05 + 0.50</p>

<p>I = 2.30 A</p>

<p><b>Including 25% Safety Margin</b></p>

<p>I<sub>required</sub> = 2.30 × 1.25</p>

<p>I<sub>required</sub> = 2.88 A</p>

<p>I<sub>required</sub> ≈ 3 A</p>

<p><b>Power Requirement</b></p>

<p>P = V × I</p>

<p>P = 12 × 2.88</p>

<p>P = 34.56 W</p>

<p><b>Result</b></p>

<p>Required Battery Capacity = 12V, 3A</p>

<p>The selected 12V battery pack is sufficient to power the ESP32, L298N motor driver, five DC motors and the water pump.</p>