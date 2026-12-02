# Investigating PTT transients: Part 2

**M9OMS MyTiMic** · Oscilloscope measurements, November 2026 · [Back to README](https://radio-uncensored.github.io/qrp-mytimic-mini-mic/) · [Part 1](https://radio-uncensored.github.io/qrp-mytimic-mini-mic/2026-11-ptt-transient.html)

## Background

[Part 1](https://radio-uncensored.github.io/qrp-mytimic-mini-mic/2026-11-ptt-transient.html) demonstrated that when activating the PTT circuit, a transient couples onto the Ring.

This test examines how the choice of TRS cable can make a measurable difference.

Typically, TRS cables are chosen for their size, flexibility, how well they coil and how they feel in the hand - their electrical characteristics are also worth considering.


## Cables tested

Three cables were tested, each 1 m long:

1. **Control cable:** the same cable used in Part 1.
2. **CPC A:** supplied by CPC, with a published datasheet (see cable construction, below).
3. **CPC B:** supplied by CPC, with a published datasheet (see cable construction, below).

| Cable | Source | Construction | Length |
| --- | --- | --- | --- |
| Control | As Part 1 | Consumer headphone cable; no datasheet | 1 m |
| Cable A | CPC | 3 twisted cores, no screen, Ø 3.0 mm | 1 m |
| Cable B | CPC | 2 cores, foil and copper screen, Ø 4.0 mm | 1 m |

## Measurement setup

All three cables were tested with the control PCB, which had no decoupling or PTT debounce components. No electret was fitted.

The method matched Test 3 of Part 1: transmitting into a dummy load on 14.150 MHz by pressing the PTT button.

The Ring-to-Sleeve signal was measured on the QMX PCB using an oscilloscope probe with a short ground spring. Channel 1 was set to 10×, AC coupling. The single-capture trigger was DC-coupled, on a falling edge at −50 mV.

The QMX was powered from a bench supply at 12.00 V.

## Test results 1: Control cable

An excursion of ≈ −500 mV, matching test results in Part 1, confirming that the measurement is repeatable.

![Control PCB with the control cable, PTT into dummy load](captures/control_cable.png)
*Control PCB, control cable. Excursion ≈ −500 mV, as in Part 1.*

## Test results 2: CPC cable A

This cable reduced the excursion reduced by more than half, to ≈ −200 mV. Its PVC sheath is not as flexible as the control cable, though it is still very light and compact in construction.

![Control PCB with CPC cable A, PTT into dummy load](captures/CABLE1.png)
*Control PCB, CPC cable A. Excursion ≈ −200 mV.*

## Test results 3: CPC cable B

This cable reduced the excursion reduced further, to ≈ −125 mV. Whilst it offers improved resistance to coupling, its physical construction might be less desirable for portable QRP operation due to its bulky TRS connectors and additional weight.

![Control PCB with CPC cable B, PTT into dummy load](captures/CABLE2.png)
*Control PCB, CPC cable B. Excursion ≈ −125 mV.*

## Cable construction

**Cable A:** three insulated cores, each 7 × 0.10 mm copper, twisted together along the length of the cable, in a 3.0 mm PVC jacket. There is no screen; the Sleeve is carried on one of the three cores. Cross section below:

![](captures/cable_a_section.svg)


**Cable B:** two insulated cores, each 10 × 0.10 mm copper, in a figure of 8 configuration. A screen of aluminium foil and 32 × 0.10 mm copper, in a 4.0 mm PVC jacket. The screen carries the Sleeve, surrounding both cores. Cross section below:

![](captures/cable_b_section.svg)

The TRS connectors themselves are not described in either datasheet.

## Summary

| Cable | Excursion | Relative to control |
| --- | --- | --- |
| Control | ≈ -500 mV | — |
| Cable A | ≈ -200 mV | ≈ 2.4× lower (≈ 8 dB) |
| Cable B | ≈ -125 mV | ≈ 4× lower (≈ 12 dB) |

The choice of TRS cable has an influence on transients measured in this test. None of the cables tested removed it entirely. For comparison, the MyTiMic PCB in Part 1 reduces those transients below a −24 mV trigger threshold. 

This test covers Ring transients only. Further testing will assess other aspects of performance, such as RF interference.

Typical consumer TRS cables do not offer data sheets - their construction and performance may vary between batches/suppliers.

---
