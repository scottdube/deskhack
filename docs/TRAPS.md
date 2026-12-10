# Traps

## ESP32 socket-row pads leave a 0.26 mm copper ring (2026-12-10)

Scott, at the LRD board's solder-mask step: the J2/J3 pads "are really small",
"supposed to be oblong", and thin rings are easy to burn or lift.

**Nothing changed them.** J2/J3 have been the stock KiCad
`PinSocket_1x15_P2.54mm_Vertical` since the first generated board (11be5e1):
1.70 mm round pads, 1.0 mm drill. The pad apertures in the SLN gerbers
(2026-08-14) and the LRD gerbers milled 2026-12 are identical. The oval pads
Scott remembers are on the geo-aux-heat board (its NodeMCU header is 2.2 x 1.7 mm
ovals).

**Why the ring is so thin:** the mill has no 1.0 mm bit. The 1.0 mm drill snaps
to 1.181 mm (the 0.813 is too small for the socket's square pins), which leaves
(1.70 - 1.181) / 2 = **0.259 mm** of copper. pcbmill's annulus gate is 0.25 mm,
so it passes by 9 microns. Rings after drilling, LRD board:

| Pads | Pad | Drill → bit | Ring |
|---|---|---|---|
| J2, J3 (ESP32 sockets), 30 | 1.70 round | 1.0 → 1.181 | **0.26** |
| R1–R7, U1, U2, 22 | 1.60 round | 0.8 → 0.813 | 0.39 |
| TP1 | 2.00 square | 1.0 → 1.181 | 0.41 |
| J1, J4, 14 | 2.60 | 1.3 → 1.181 | 0.71 |

**For the next revision:** at 2.54 mm pitch with 0.5 mm clearance a pad can be
at most 2.04 mm along the row, but it can be much longer across the row. Use
oval pads about **2.0 x 3.0 mm, long axis across the row** on J2/J3 and on the
DIP-4 rows (ring 0.41 mm along the row, 0.91 mm across). The resistors at
7.62 mm pitch have room for round 2.2–2.5 mm pads. A 1.0 mm (#60) bit in the
set would also lift the socket ring to 0.35 mm on the existing footprint.
Not changed on this board: it is milled.
