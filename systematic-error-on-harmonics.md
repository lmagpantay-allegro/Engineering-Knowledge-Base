# Opens and Shorts Validation

**Category:** Test Development

**Technology:** TMR

**Document Type:** Technical Reference

**Original HTML:** [systematic-error-on-harmonics.html](https://github.com/lmagpantay-allegro/Engineering-Knowledge-Base/blob/main/Note_systematic_error_harmonics_v2.html)
---

## Overview

Enter your overview here.

## Objective

Enter the objective here.

## Procedure

Enter the procedure here.

## Results

Enter your findings here.

## Issues Encountered

Document any issues.

## Lessons Learned

Document important observations.

## References

Add relevant links.
<!doctype html><html lang="en"><head><meta charset="utf-8"><title>Note: systematic error, harmonics and v2 over-correction</title>
<style>body{font-family:Segoe UI,Arial,sans-serif;max-width:960px;margin:24px auto;padding:0 18px;color:#222;line-height:1.55}h1{font-size:25px;margin-bottom:4px}h2{margin-top:30px;border-bottom:2px solid #0b5cab;padding-bottom:4px;color:#0b3d73}
table{border-collapse:collapse;margin:10px 0;font-size:14px}th,td{border:1px solid #cfd6de;padding:5px 10px;text-align:left;vertical-align:top}th{background:#eaf1f8}
code,pre{background:#f4f6f8;font-family:Consolas,monospace;font-size:13px}pre{padding:10px;overflow-x:auto;border:1px solid #e1e5ea}code{padding:1px 4px}
.box{border-left:5px solid #0b5cab;background:#eef5fc;padding:8px 14px;margin:14px 0}.warn{border-left-color:#c0392b;background:#fdf0ee}.sub{color:#666}</style></head><body>
<h1>Note: systematic error in the reference, harmonics, and what v2 removes</h1>
<div class="sub">33209 coupon-board position correction &middot; companion to <code>Coupon_correction_v2_ideal_target.html</code> &middot; written 2026-12-17</div>
<div class="box"><b>One-paragraph version.</b> The loose-part reference is not a perfect sine/cosine: its signals carry a small, identical-for-every-part 3rd harmonic (about 0.55%), which produces a fixed angle error of 0.3&ndash;0.4&deg; (called S). v1 keeps that error because it moves the board onto the reference waveform. v2 moves the board onto a perfect sine/cosine pair, so it deletes S. That makes v2 data cleaner than loose-part data. The data cannot say whether S comes from the device or from the test hardware.</div>

<h2>1. What a harmonic is (simple)</h2>
<p>As the magnet turns once (360&deg;), the Cos output should trace a perfect wave that goes around exactly once. That is the <b>fundamental</b> (1st harmonic). Real signals are never perfect: they are the fundamental plus small copies that cycle 2, 3, 4 or more times per turn. Those copies are the <b>harmonics</b>. "A 3rd harmonic of 0.55%" means a small extra ripple that cycles three times per turn, 0.55% as tall as the main wave. It slightly flattens or sharpens the wave, and the angle calculated from Cos and Sin then wobbles a little.</p>
<svg viewBox="0 0 520 170" width="100%" style="max-width:620px"><rect width="520" height="170" fill="#fff"/><line x1="40" x2="480" y1="80" y2="80" stroke="#bbb"/><polyline points="40.0,25.0 43.7,25.1 47.3,25.3 51.0,25.7 54.7,26.2 58.3,26.9 62.0,27.7 65.7,28.7 69.3,29.8 73.0,31.0 76.7,32.4 80.3,33.9 84.0,35.5 87.7,37.3 91.3,39.1 95.0,41.1 98.7,43.2 102.3,45.4 106.0,47.7 109.7,50.0 113.3,52.5 117.0,55.0 120.7,57.6 124.3,60.3 128.0,63.0 131.7,65.8 135.3,68.6 139.0,71.4 142.7,74.3 146.3,77.1 150.0,80.0 153.7,82.9 157.3,85.7 161.0,88.6 164.7,91.4 168.3,94.2 172.0,97.0 175.7,99.7 179.3,102.4 183.0,105.0 186.7,107.5 190.3,110.0 194.0,112.3 197.7,114.6 201.3,116.8 205.0,118.9 208.7,120.9 212.3,122.7 216.0,124.5 219.7,126.1 223.3,127.6 227.0,129.0 230.7,130.2 234.3,131.3 238.0,132.3 241.7,133.1 245.3,133.8 249.0,134.3 252.7,134.7 256.3,134.9 260.0,135.0 263.7,134.9 267.3,134.7 271.0,134.3 274.7,133.8 278.3,133.1 282.0,132.3 285.7,131.3 289.3,130.2 293.0,129.0 296.7,127.6 300.3,126.1 304.0,124.5 307.7,122.7 311.3,120.9 315.0,118.9 318.7,116.8 322.3,114.6 326.0,112.3 329.7,110.0 333.3,107.5 337.0,105.0 340.7,102.4 344.3,99.7 348.0,97.0 351.7,94.2 355.3,91.4 359.0,88.6 362.7,85.7 366.3,82.9 370.0,80.0 373.7,77.1 377.3,74.3 381.0,71.4 384.7,68.6 388.3,65.8 392.0,63.0 395.7,60.3 399.3,57.6 403.0,55.0 406.7,52.5 410.3,50.0 414.0,47.7 417.7,45.4 421.3,43.2 425.0,41.1 428.7,39.1 432.3,37.3 436.0,35.5 439.7,33.9 443.3,32.4 447.0,31.0 450.7,29.8 454.3,28.7 458.0,27.7 461.7,26.9 465.3,26.2 469.0,25.7 472.7,25.3 476.3,25.1 480.0,25.0" fill="none" stroke="#0b5cab" stroke-width="2"/><polyline points="40.0,18.4 43.7,18.6 47.3,19.0 51.0,19.8 54.7,20.9 58.3,22.2 62.0,23.8 65.7,25.7 69.3,27.7 73.0,30.0 76.7,32.4 80.3,34.9 84.0,37.5 87.7,40.3 91.3,43.0 95.0,45.8 98.7,48.5 102.3,51.3 106.0,53.9 109.7,56.6 113.3,59.1 117.0,61.5 120.7,63.9 124.3,66.2 128.0,68.3 131.7,70.4 135.3,72.4 139.0,74.4 142.7,76.3 146.3,78.2 150.0,80.0 153.7,81.8 157.3,83.7 161.0,85.6 164.7,87.6 168.3,89.6 172.0,91.7 175.7,93.8 179.3,96.1 183.0,98.5 186.7,100.9 190.3,103.4 194.0,106.1 197.7,108.7 201.3,111.5 205.0,114.2 208.7,117.0 212.3,119.7 216.0,122.5 219.7,125.1 223.3,127.6 227.0,130.0 230.7,132.3 234.3,134.3 238.0,136.2 241.7,137.8 245.3,139.1 249.0,140.2 252.7,141.0 256.3,141.4 260.0,141.6 263.7,141.4 267.3,141.0 271.0,140.2 274.7,139.1 278.3,137.8 282.0,136.2 285.7,134.3 289.3,132.3 293.0,130.0 296.7,127.6 300.3,125.1 304.0,122.5 307.7,119.7 311.3,117.0 315.0,114.2 318.7,111.5 322.3,108.7 326.0,106.1 329.7,103.4 333.3,100.9 337.0,98.5 340.7,96.1 344.3,93.8 348.0,91.7 351.7,89.6 355.3,87.6 359.0,85.6 362.7,83.7 366.3,81.8 370.0,80.0 373.7,78.2 377.3,76.3 381.0,74.4 384.7,72.4 388.3,70.4 392.0,68.3 395.7,66.2 399.3,63.9 403.0,61.5 406.7,59.1 410.3,56.6 414.0,53.9 417.7,51.3 421.3,48.5 425.0,45.8 428.7,43.0 432.3,40.3 436.0,37.5 439.7,34.9 443.3,32.4 447.0,30.0 450.7,27.7 454.3,25.7 458.0,23.8 461.7,22.2 465.3,20.9 469.0,19.8 472.7,19.0 476.3,18.6 480.0,18.4" fill="none" stroke="#c0392b" stroke-width="1.6"/><text x="40" y="160" font-size="11">0&deg;</text><text x="250" y="160" font-size="11">180&deg;</text><text x="470" y="160" font-size="11">360&deg;</text><text x="48" y="18" font-size="11" fill="#0b5cab">blue: ideal Cos (fundamental only)</text><text x="48" y="32" font-size="11" fill="#c0392b">red: same plus a 3rd harmonic (drawn 20x larger than the real 0.55%)</text></svg>
<p><b>It is common.</b> A 3rd harmonic of about 0.5% is typical for a magnetic angle sensor and is not a sign of a bad part.</p>
<table><tr><th>Order</th><th>In the Cos/Sin signals</th><th>Typical cause</th></tr>
<tr><td>1st (fundamental)</td><td>the wanted signal: offset, amplitude, phase</td><td>calibrated out by the datalog</td></tr>
<tr><td>2nd</td><td>a wave twice per turn</td><td>non-uniform field or part off-centre in the magnet; also uncalibrated offset or gain mismatch</td></tr>
<tr><td>3rd</td><td>a wave three times per turn</td><td>most common: slightly non-linear or saturating sensor response, or a field that is not a pure rotating field</td></tr>
<tr><td>4th, 5th, higher</td><td>smaller ripples</td><td>higher-order non-linearity, or a stepping/positioning artefact of the tester</td></tr></table>
<p><b>Rule of thumb for angle error:</b> a harmonic of order n in the signals appears in the angle error at orders n&minus;1 and n+1. A 3rd harmonic therefore gives angle error at the 2nd and 4th harmonics. For equal 3rd harmonics &epsilon; of opposite sign in the two channels, the 4th-harmonic angle error is about <code>&epsilon; &times; 57.3&deg;</code> (checked numerically: 0.5% gives 0.286&deg;).</p>

<h2>2. Why we say the reference has a systematic error</h2>
<p>"Error" means deviation from an ideal sensor in a perfect rotating field: <code>Cos = Oc + A&middot;cos&theta;</code>, <code>Sin = Os + A&middot;sin&theta;</code> with &theta; = 22.5&deg;&middot;k. The datalog's compAngle is exactly zero for that ideal pair after offset, gain mismatch, orthogonality and a constant angle offset are removed. What is left is a real deviation, and the reference mean has some:</p>
<ol><li><b>compAngle of the reference mean waveform is not zero:</b> S = max|e<sub>ref</sub>[k]| = 0.31&ndash;0.42&deg; at base field (Cold 0.39&ndash;0.42, Room 0.31&ndash;0.34, Hot 0.34&ndash;0.37; 900G 0.19&ndash;0.34).</li>
<li><b>The signals have a 3rd harmonic</b> of 0.53&ndash;0.58% in each channel (Room base field). A perfect pair has none.</li>
<li><b>It is not noise.</b> Splitting the 329 parts into odd and even halves gives the same systematic waveform: correlation 1.000, rms difference 0.007&deg;. Part-to-part spread is only 0.05&ndash;0.07&deg; rms.</li>
<li><b>The formula explains it:</b> &epsilon; of about 0.55% gives about 0.31&deg; at the 4th harmonic; measured 0.30&deg; (Room base). The reference angle error is mostly 4th harmonic (h4 0.30 against h2 0.05).</li></ol>
<p>This is the same quantity the 0.7&deg; ABSMAX limit is applied to, so S counts toward the specification.</p>

<h2>3. How v2 removes it</h2>
<p>Write the reference mean as <code>ref[k] = ideal[k] + d[k]</code>, where <code>d[k]</code> is the reference's distortion (the 3rd harmonic and the rest). <code>ideal[k]</code> is built from only three fitted numbers per channel (offset, amplitude, phase), with equal amplitudes and exactly 90&deg; between channels.</p>
<table><tr><th>Version</th><th>Factor</th><th>Board mean becomes</th><th>Keeps d[k]?</th></tr>
<tr><td>v1</td><td><code>ref[k] &minus; board_mean[k]</code></td><td><code>ref[k]</code></td><td>yes</td></tr>
<tr><td>v2</td><td><code>ideal[k] &minus; board_mean[k]</code></td><td><code>ideal[k]</code></td><td>no</td></tr></table>
<p>The two factors differ by exactly <code>d[k]</code>: <code>corr_v2[k] &minus; corr_v1[k] = ideal[k] &minus; ref[k] = &minus;d[k]</code>. Example (Left, Room, Vccmin, base field, Cos1, angle 1): v1 &minus;3.66 mV, v2 &minus;2.92 mV, so d[1] = &minus;0.74 mV there. After v2 the board's mean compAngle is zero by construction; each part keeps only its own deviation from the board mean (corrected mean ABSMAX 0.157&deg;).</p>
<p>The reference is not itself corrected. It is used only for offset, amplitude and phase (the same things the datalog calibration uses); its harmonic content is discarded.</p>

<h2>4. Size of the over-correction and a formula to bound it</h2>
<p>With <code>S = max<sub>k</sub> |compAngle(reference mean)[k]|</code>, v2 removes the full S and v1 keeps it. For small angles the errors add, so for any part:</p>
<pre>ABSMAX_v2  &le;  ABSMAX_loose-part-equivalent  &le;  ABSMAX_v2 + S</pre>
<table><tr><th>Check (cross-validated, 4,560 checks)</th><th>Failures at 0.7&deg;</th></tr>
<tr><td>v2</td><td>4</td></tr><tr><td>v1 (closest to the loose-part criterion)</td><td>113</td></tr><tr><td>v2 with the worst-case limit 0.7 &minus; S</td><td>331 (upper bound: assumes the common error and a part's own deviation peak at the same angle)</td></tr></table>
<p>So v2 passes about 109 checks (2.4%) that a loose-part-equivalent criterion would fail. Mean corrected board error is 0.16&deg; for v2 against about 0.37&deg; for the loose parts.</p>

<h2>5. Hardware or device? What the data can and cannot say</h2>
<p><b>The reference alone cannot separate the two</b>; both land in the same d[k]. Suggestive evidence only:</p>
<ul><li>The 4th harmonic is nearly the same at all four board positions (0.4&ndash;0.55&deg; Cold base against 0.36&deg; reference) while the 2nd harmonic changes hugely with position (0.05 to 1.0&deg;). That points away from magnet-position geometry for the 4th harmonic.</li>
<li>The 900G systematic waveform correlates at &minus;0.81 with the base-field one. A sign change with field strength points more to a device response than to a fixed fixture angle error. This is a physical argument, not a proof.</li></ul>
<p><b>Data needed to prove the origin:</b></p>
<ul><li>The same parts measured on a second tester or magnet setup. What follows the setup is hardware; what follows the devices is the device. This is the decisive test.</li>
<li>A different device type measured on the same tester: the same 4th-harmonic pattern would point to the tester.</li>
<li>Parts clocked by 90&deg; or 180&deg; in the socket.</li>
<li>An independent measurement of the applied field angle (calibrated encoder or field-vector reading).</li>
<li>More lots (only LXAA and LXAB so far).</li></ul>

<h2>6. What it means for choosing v1 or v2</h2>
<ul><li>If S comes from the device or from a tester shared with production, production parts will show it and the 0.7&deg; limit already includes it. Then <b>v1</b> (or a blend near w = 0.85, not built) is the right comparison and v2 hides a real, expected error.</li>
<li>v2 is justified only if S exists on the coupon board but not in production, or if it is used purely as a screening aid and labelled as such.</li></ul>
<p class="sub">Numbers come from the loose-part reference (329 parts, lot LXAB) and the four board files (about 95 parts each, lot LXAA). Cold/Hot angle-error figures use my own-fit model, verified at Room only. Scripts: <code>C:\Local_Drive\AI3\study\scripts\overcorr.py</code>, <code>blend_sweep.py</code>, <code>clean_ref_study.py</code>.</p>
</body></html>
