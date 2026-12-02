# M9OMS MyTiMic

A compact microphone for the QRP Labs QMX / QMX+.

**Store listing:** [M9OMS MyTiMic](https://m9oms.com/product/mytimic_v_1-microphone/) – https://m9oms.com/product/mytimic_v_1-microphone/


---

## PCB features

- PTT debounce filter
- RF bypass capacitor (C0G)
- Stitched ground planes

## Why the PTT filter?

Some QMX users report a false "G" (GPS protection) indication when keying up with a PTT microphone.

This repository investigates the effectiveness of adding an RC filter to the PTT line, to reduce coupling onto the Ring. TRS cables are also compared, to show how much the cable itself contributes.

## Measurements so far

| Comparison | Board without filter | MyTiMic |
| --- | --- | --- |
| Ring transient on PTT press, Mic Test mode (PA inactive) | ≈ −500 mV excursion | No capture at −24 mV trigger (10 presses) |
| Ring transient on PTT press, transmitting into dummy load | ≈ −500 mV excursion | Small PA-related excursion at −24 mV trigger; none at −50 mV |

Full details are in Part 1 (linked below).


### TRS cables

| Cable | Construction | Ring transient, unfiltered PCB |
| --- | --- | --- |
| Consumer headphone cable | Unknown | ≈ −500 mV |
| Cable A (default) | 3 twisted cores, unscreened, Ø 3.0 mm | ≈ −200 mV (≈ 8 dB lower) |
| Cable B (screened option) | 2 cores, foil and copper screen on Sleeve, Ø 4.0 mm | ≈ −125 mV (≈ 12 dB lower) |

Full details are in Part 2 (linked below).

## Compatibility

Component values were chosen using the published QMX schematic from QRP Labs. Results should not be assumed to apply to other radios that use the same TRS pinout.

## Oscilloscope measurements

| Date | Link |
| --- | --- |
| November 2026 | [Investigating PTT transients - Part 1: PCB](https://radio-uncensored.github.io/qrp-mytimic-mini-mic/2026-11-ptt-transient.html)<br>https://radio-uncensored.github.io/qrp-mytimic-mini-mic/2026-11-ptt-transient.html |
| November 2026 | [Investigating PTT transients - Part 2: TRS cables](https://radio-uncensored.github.io/qrp-mytimic-mini-mic/2026-11-ptt-transient2.html)<br>https://radio-uncensored.github.io/qrp-mytimic-mini-mic/2026-11-ptt-transient2.html |

---

<div class="intro">
  <p><strong>LAUNCHING SOON.</strong></p>
  <p><strong>MyTiMic</strong> is a robust pocket-sized <strong>microphone</strong>, designed for portable operating.</p>

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Value</th>
      <th>Note</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Size</td><td>46.8 × 18 × 14.7 mm</td><td>Fully assembled</td></tr>
    <tr><td>Capsule</td><td>AOM-5024L-HD-F-R</td><td>-24dB omnidirectional electret</td></tr>
    <tr><td>Connector</td><td>3.5 mm TRS jack</td><td>Threaded</td></tr>
    <tr><td>Compatibility</td><td>QMX, QMX+</td><td>—</td></tr>
    <tr><td>Mic weight</td><td><11 g</td><td>Assembled</td></tr>
    <tr><td>Cable weight</td><td><18 g</td><td>Compact cable</td></tr>
  </tbody>
</table>

<div class="section-header">Design Notes</div>

<ul class="kit-list">
  <li>PTT debounce filter (≥26 dB transient reduction, bench tested).</li>
  <li>RF bypass capacitor (C0G).</li>
  <li>Stitched ground planes.</li>
  <li>Threaded 3.5 mm jack, secured to the shell.</li>
  <li>Nylon PA 12 S shell, secured with an M3 screw.</li>
</ul>

<div class="section-header">Note</div>

<div class="callout">
  <p style="margin:0 0 8px 0;">The default cable is a compact 1 m cable (Cable A, see bench measurements). A screened no-cost option (Cable B) is available.</p>
</div>

<div class="section-header">What's in the BOX</div>

<ul class="kit-list">
  <li>MyTiMic PCB (assembled)</li>
  <li>PUI AOM-5024L-HD-F-R electret capsule</li>
  <li>Short silicone wires</li>
  <li>MJF PA 12 S nylon housing</li>
  <li>Thin foam tape (6 mm x 1 mm) to wrap the capsule</li>
  <li>1 × M3 countersunk 10 mm screw</li>
  <li>1 × compact TRS cable (no cost option: screened)</li>
</ul>
<p style="font-size:13px; color:#333; margin: 8px 0;"><strong>Soldering required:</strong> two short wires from the PCB to the electret capsule (connect as marked on the PCB).</p>
