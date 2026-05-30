

<h2>Battery / Adapter Selection Calculation</h2>

<p><strong>Current Requirement</strong></p>

<div class="math">
5 Motors = 5 × 0.3 = 1.5 A
</div>

<div class="math">
ESP32 = 0.25 A
</div>

<div class="math">
L298N Driver = 0.05 A
</div>

<div class="math">
9V Water Pump = 0.50 A
</div>

<p>Total Current:</p>

<div class="math">
I = 1.5 + 0.25 + 0.05 + 0.50
</div>

<div class="math">
I = 2.30 A
</div>

<p>Adding 25% Safety Margin:</p>

<div class="math">
Irequired = 2.30 × 1.25
</div>

<div class="math">
Irequired = 2.88 A
</div>

<p>Power Requirement:</p>

<div class="math">
P = V × I
</div>

<div class="math">
P = 12 × 2.88
</div>

<div class="result">
P = 34.56 W
</div>

<h3>Selected Battery</h3>

<div class="result">
12V, 3A Battery Pack
</div>

</body>
</html>