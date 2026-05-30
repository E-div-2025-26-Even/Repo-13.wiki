<!DOCTYPE html>
<html>
<head>
<title>Motor Selection Calculation</title>
<style>
body{font-family:Arial;margin:40px;line-height:1.8;}
.math{background:#f4f4f4;padding:8px;margin:10px 0;border-left:4px solid #007bff;}
.result{background:#d4edda;padding:10px;font-weight:bold;border-left:5px solid #28a745;}
</style>
</head>
<body>

<h2>Motor Selection Calculation</h2>

<p><strong>Selected Motor:</strong></p>

<div class="math">
60 RPM DC Geared Motor
</div>

<div class="math">
Rated Torque = 3.6 kg·cm
</div>

<p>Conversion:</p>

<div class="math">
1 kg·cm = 0.0981 N·m
</div>

<div class="math">
Tm = 3.6 × 0.0981
</div>

<div class="math">
Tm = 0.353 N·m
</div>

<p>Total Torque from 5 Motors:</p>

<div class="math">
Ttotal = 5 × 0.353
</div>

<div class="result">
Ttotal = 1.765 N·m
</div>

<p>Comparison:</p>

<div class="math">
1.765 > 0.797
</div>

<div class="result">
Selected Motors Satisfy Torque Requirement
</div>

</body>
</html>