# PCB layout blocks

References are the board's current ones; most of this was written before the 2026-10-20 re-annotation (`1d9cbbe`).
The block renders (`*.png`, and their file names) and the copper zone names (`U12_OUT`, `U4_SW`, ...) still carry the old
references. Parts since removed are named by what they did, except the PTC, F1.

Each IC is laid out with its own parts first, off the board, to its datasheet's layout guidance: placement, local
tracks and copper fills, ground vias to the In1 plane. Blocks are then placed on the board as units and joined by hand.
Edits go through Konnect (live KiCad over IPC). Renders: `hw/tools/pcbdump.py` (KiCad's python) then
`hw/tools/render.py`; F.Cu only, colour by net.

Staging: a temporary second board outline (x 0-130, y 64-124) and an In1 GND zone (`STAGING_In1_GND`) under it, so
the block fills fill and its vias land on a plane as they will on the board. Both are removed once every block is on
the board.

Netclasses and limits (`hw/minimeater.kicad_pro`, `hw/minimeater.kicad_dru`): JLCPCB 4-layer capabilities, 0.1 mm
clearance in every class. Widths: Default/Analog 0.2 (TIPx, AINx, VREF_PROBE), Power 0.5 (3V3, 3V3A, 3V3A_FILT,
VBUS_LDO), PowerHigh 0.8 (VBUS_RAW, VBUS_F, VFAN, VSERVO, BUCK_SW), GND 0.4, USB 0.27 (90 ohm edge-coupled on F.Cu
over In1, 7628 prepreg ~0.21 mm). Vias 0.6/0.3, and 0.45/0.3 in pads under 0.8 mm (0402s, SOT-23 and SOIC leads): via-in-pad is
filled and capped, so a via goes in the pad it serves wherever it fits without rerouting another net. 0.45/0.3 is JLC's
included minimum; anything smaller costs more.

## U5 TLV62569 buck (3V3), origin (20, 75)

![U5](u4.png)

Datasheet SLVSDG1C section 10, figure 20 (DBV):

- Cin and the inductor as close to the IC as possible; power paths short and wide: VIN, SW and VOUT are fills, not
  traces. U5 is turned 180 degrees so the pins fall as in figure 20: VIN top left, SW top right, GND right middle,
  FB bottom left, EN bottom right.
- L1 straight above SW; the SW fill is only the overlap between pin 3 and L1 pad 1 (smallest switching area).
- C2 (100 nF) then C1 (10 uF) beside VIN on the VIN fill; their grounds drop to In1 (C1 via in pad, C2 via beside).
- C11, C17 (10 uF) under L1's output pad on the VOUT fill; ground pads with vias in the pad, a via beside pin 2, a
  ground fill from pin 2 to both, so the output loop is closed on top.
- EN is tied to VIN under the package body (0.25 mm, 0.35 mm from both pin rows): no via.
- FB is a signal: R5/C4/R3 sit below, away from SW; FB drops straight from pin 5. The 3V3 sense runs from C17's pad
  round the outside of the block (as figure 20's sense trace), so it reads the output capacitor and never passes SW.

## U6 TLV75533P analog LDO (3V3A), origin (40, 75)

![U6](u5.png)

Datasheet SBVS320D section 7.4, figure 7-7 (DBV), at the footprint's own orientation: IN top left, OUT top right,
GND left middle, EN bottom left, NC bottom right.

- Cin (C6, 1 uF) and Cout (C19 1 uF, then C22 100 nF) right at their pins, as close as the courtyards allow.
- C6's ground pad sits beside pin 2, joined on top: the input loop closes on F.Cu without going through a via.
- The ground fill wraps under the package from C6 to C19/C22 (figure 7-7's ground plane), with a via at each end.
- FB1 (from VBUS_F) feeds the VBUS_LDO fill at the far left, so VBUS_F arrives from outside the block.
- EN is tied to IN under the package body, as on U5. NC (pin 4) is left unconnected.
- FB2, R8 and C8/C13 (the VREF_PROBE filter) belong to the ADC end of 3V3A and go in the U8 block.

## U7, U12 TPS2553 load switches (fan, servo), origins (60, 75) and (75, 75)

![U12, U7](u6_u7.png)

Datasheet SLVS841F section 12, figure 30, at the footprint's own orientation: IN top left, GND left middle, EN bottom
left, OUT top right, ILIM right middle, FAULT bottom right. The two blocks are identical (U7 fan: C9, R18, R17, C10,
C15; U12 servo: C41, R42, R38, C35, C33).

- The 100 nF bypass on IN (C9/C41) sits at pin 1 with its ground pad beside GND pin 2, joined on top: the
  "low-inductance" IN-GND connection, plus a via.
- R_ILIM (R17/R38) stands right beside ILIM, under 1 mm of trace ("as short as possible" for current-limit accuracy),
  grounded with a via and through the output-cap ground fill.
- Output: 100 nF (C10/C35) then 10 uF (C15/C33, via in the ground pad) on the OUT fill, which runs over R_ILIM. The
  bulk at the connectors (C27, C32/C30) is placed with J6/J7.
- EN pull-down (R18/R42) beside EN; the MCU's EN comes in from below.
- FAULT leaves under the body and out the top between the IN and OUT fills, as in figure 30. R19 (the shared
  LOAD_FAULT pull-up) is placed when the two blocks go on the board.

## U1 TPD4E05U06 USB ESD behind J1, with R1/R2 (minimeat-0qm)

![U1](u2.png)

One TPD4E05U06DQAR (the probe jacks' part, U2/U3) replaces the two USBLC6-2SC6 and their bypass capacitor: D+, D- and
both CC lines on one 0.5 pF, 5.5 V working array with no VBUS pin to decouple. Laid out on the board directly, centred under
J1 (x 4.2, J1's peg holes are at 1.31 and 7.09), rotation 0. Datasheet SLVSBO7O section 10 and figure 7-11: each
channel's NC pad is tied to its I/O pad across the package (1/10, 2/9, 4/7, 5/6) so the line runs straight through
the part, and the GND pads 3/8 are joined down the middle.

- Channels follow J1's pad order, left to right CC2, D+, GND, D-, CC1 (pins 1/10, 2/9, 3/8, 4/7, 5/6), so every
  line drops from J1 into its own lane: CC2 (B5) straight down past R2, D+ (B6 and A6 merged on F.Cu at y 9.8) at
  x 3.7, D- (A7 hopped 1 mm on In2 to B7, the one crossing J1's interleaved pads force) jogging 0.25 mm onto x 4.7,
  CC1 (A5) jogging 0.25 mm onto x 5.2. The D+/D- jogs are mirror images about J1's centre.
- GND: one via straight below the 3/8 tie, between the D+ and D- lanes; the D+ merge leaves no room for one above.
- CC2 leaves the tie between pins 1/10 west to R2's line. CC1 drops through a via below pin 4 and runs west on B.Cu
  under the pair to R1's line. R1/R2 (Rd 5.1k) sit between J1 and U1, each with its ground on J1's GND pad or a via.

## VBUS entry: D1, F1, C5, C16, C18, origin (110-121, 75) (F1 since replaced by U4, below)

![VBUS entry](vbus_entry.png)

D1 (SMF5V0A TVS) on VBUS_RAW at the input, then F1 (PTC), then the VBUS_F bulk: C16 100 nF, C18 10 uF, C5 100 uF,
all on one fill per net with their ground pads on a common ground strip. Vias in the ground pads (D1, C18, two in
C5's) and one beside C16. In placement D1 goes as close to J1's VBUS pads as it can.

## U4 TPS259531 eFuse, on the board where F1 was (minimeat-8s2)

![U4](u12-efuse.png)

Replaces the F1 PTC between VBUS_RAW and VBUS_F (docs/sim/power.md: soft start, 5.7 V output clamp, 2.04 A limit).
Laid out on the board directly (one IC, five passives). Datasheet SLVSE57C section 11, figure 68, reproduced in its
own orientation (rotation 0): pin 1 top left, IN 3/4 lower left, OUT 5 lower right, GND 8 top right.

- IN on the VIN fill: VIN_RAW now steps right under pins 3/4. OUT on its own fill (U12_OUT, priority 3), widened
  right under R7 and dropping into U7_IN, so the current path is copper, not pins and traces ("short, sized for twice
  the load").
- GND at the device: the exposed pad has two 0.6/0.3 vias to the In1 plane (clear of the In2 VBUS_F run at x 3.85-4.85);
  pin 8 and the exposed pad share a solid GND fill (U12_GND_TOP, priority 4) that also takes the support parts' ground
  ends, the figure's "power ground".
- Support parts at their pins, ends to the device's ground: C3 dVdt (10 nF) straight up from pin 1; the EN divider
  left of the part as in the figure, R6 100k to VIN (sitting in the VIN_RAW fill) and R4 43.2k up to ground; R7
  ILM 1k to the right of pin 7. EN (pin 2) is boxed in by pin 1, pin 3 and the pad, so it leaves left along its row.
- C7 100 nF from IN to ground right under pins 3/4 (the "high frequency bypass" of the figure); FLT (6) open.
- Zones were reshaped and the redundant ones removed with KiCad closed through its python API; DRC: no errors.

## U11 INA181A1 servo current sense with R39 shunt, staged at (-25, 40) (minimeat-sp4; placed in 55j, below)

![U11](u13_isense.png)

Added after the board was routed (minimeat-vpg: servo stall seen as current, not only on the TPS2553 fault line), so
it has its own small staging outline left of the board (x -31 to -20, y 35-44.5) with an In1 GND zone
(`STAGING_In1_GND`); both go when the block is placed (minimeat-55j). Datasheet SBOS793H section 8.4, figure 8-11
(single channel, SC70), reproduced in its own orientation: U11 at rotation 90 puts OUT 6, IN- 5, IN+ 4 along the top
and REF 1, GND 2, VS 3 along the bottom, as drawn.

- Kelvin connection: R39 (0.1 ohm 0402) lies above the part, VSERVO (load) pad left and VSERVO_SW (bus) pad right,
  current flowing right to left as in the figure. The two 0.2 mm sense lines drop straight from the pads' inner halves
  to IN- and IN+, equal length (1.86 mm), 0.45 mm apart. The 0.8 mm power stubs enter the pads from their outer ends
  and stop 0.15 mm short of the sense taps, so the current does not run along a sense line. A stock 2-pad 0402 does
  this; a 4-terminal or net-tie footprint was considered and is not needed while the power copper is tracks (a power
  fill over the pad would swallow the taps: keep VSERVO/VSERVO_SW fills off the inner halves in placement).
- Bypass: C37 100 nF straight under VS and GND, ground pad left with its via beside it (figure's "VIA to Ground
  Plane"), 3V3 entering from the right. REF tied to the GND pin along the bottom row (unidirectional, 0 V at 0 A).
- Output: OUT left into R41 1k, C38 100 nF to ground straight below R41's far end (the pin side of the filter, its own
  ground via), SERVO_ISENSE leaves left toward U10 IO2 (pin 27; was IO6 until minimeat-9jn). In placement it is a quiet 0.2 mm line away from BUCK_SW, the
  fan PWM and the servo signal.
- Block 6 x 5.5 mm. DRC in the box: only the connections that lead out of the block.

## U2, U3 TPD4E05U06 probe ESD, on the board behind the jacks (minimeat-plr)

![U2, U3](u9_u14.png)

Datasheet SLVSBO7O section 7.4, figure 7-11: straight-through routing. Each line runs straight across the part over
its I/O pad and the NC pad opposite (the schematic ties the NC pins to the I/O pins, which the datasheet allows:
"used for optional straight-through routing"). Tip and ring of a jack sit side by side: U2 is TIP1, RING1, GND,
TIP2, RING2 (pins 1/10, 2/9, 3/8, 4/7, 5/6) and U3 the same for jacks 3 and 4. Both rotation 0 at y 15.9, U2 at
x 20.5 and U3 at x 30.2, centred on U8 (x 25.35).

- Jack escape, one shape on all four jacks: tip (pad 6) and ring (pad 4) run in along the pad row, between the
  jack's two peg holes, and turn down together with level 45 degree bends (y 6.85 to 7.35) into a 0.5 mm-pitch pair
  in the channel between the lower peg hole and the GND/NC pad beside it: J2 on the right of its hole (x 16.4/16.9),
  J3, J4 and J5 on the left of theirs (jack x -1.7/-1.2).
- Each pair turns 45 degrees straight into its TVS columns; every pair's bends are level and every entry is at y 14.5.
  J5's pair turns west under J4's GND/NC pads at y 12.3/12.8 (the ring on the level of the top of J4's diagonal),
  both of its 45 degree bends on x 32.9, and drops into U3 beside J4's pair.
- Below each part, the inner tip (TIP2, TIP4) runs straight on to its 1k (R14, R16) and the outer one (TIP1, TIP3)
  jogs 0.5 mm onto its own (R13, R15), so the four tips meet the U8 block on its x 20 / 21 / 29.7 / 30.7 columns.
  The rings drop through a via straight under their pads (y 17.0) to B.Cu and join the bundle to the pull-ups. The
  GND pads join down the middle to one via at y 17.6, between the ring vias. No GND via above the parts: the In2
  VBUS_F run crosses at y 14.75.
- The 0.2 mm lines match the 0.2 mm pads; 0.3 mm gaps between lines meet the Analog class 0.25 mm.

## U9 ATECC608B secure element, origin (40, 95)

![U9](u11.png)

The summary datasheet (DS40002239B) gives no layout guidance; standard practice: C28 (100 nF) beside VCC (pin 8)
with its own ground via, GND (pin 4) to a via at its outer end. NC pins 1-3, 7 left open. SDA/SCL (5, 6) leave to
the right toward the bus; the pull-ups (R26/R25) sit with the MCU.

## U8 ADS122C04 probe ADC, origin (80, 102)

![U8](u8.png)

Datasheet SBAS751B section 11, figure 83 (TSSOP turned 180 degrees as in the figure: REFP/AIN1/AIN0/AVDD/DVDD/
DRDY/SDA/SCL down the left, REFN/AIN2/AIN3/AVSS/DGND/RESET/A1/A0 down the right). Block: U8, C23-C25, R20, the
VREF_PROBE filter (FB2, R8, C8, C13), the four 0.1% bias resistors (R9-R12) and the input RC filters
(R13-R16, C12, C14, C20, C21).

- Analog and digital apart: inputs and reference at the top (toward the jacks), DRDY/SDA/SCL leave at the bottom
  (toward the MCU), SDA and DRDY under the package body.
- The two halves mirror each other. Each TIP line runs dead straight from the top of the block to its 1k (R13-R16,
  1 mm apart, level). The outer channels' bias resistors (R9/R10) lie across the inner TIP lines, which pass under
  their bodies between the pads (0603: 0.325 mm each side of a 0.2 mm line), so VREF_PROBE reaches all four from one
  trunk on F.Cu; the inner bias resistors (R11/R12) hang under them, sitting on their own TIP line.
- Input filters as in the figure: from each 1k, AIN goes straight on to its pin (a 45 degree run into AIN1/AIN2, a
  short jog and the 100 nF on the AIN0/AIN3 pin row). The inner channels' 100 nF caps (C12/C14) sit on either side
  of C13 above the package, their ground pads on a via each (C14 shares C13's); the 45 degree feed to them clears the
  REFP/REFN pin corners by 0.17 mm. The outer caps (C20/C21) sit level with pins 11/6, ground vias outboard.
- Reference: C13 sits right across REFP and REFN (the figure's cap between them), both reached under the package
  body; REFN is ground and C13's ground has a via. The VREF_PROBE trunk runs across between the bias resistor rows
  and feeds all four, C13 (straight down) and C8 (10 uF), which lies sideways in the gap between R11 and R12 with
  its VREF pad on the C13 feed and a via in its ground pad. FB2 and R8 (the 3V3A filter) sit in a row above the
  trunk between R9 and R10; 3V3A arrives at FB2 through one via (the middle of the block is enclosed by the
  TIP2/TIP3 lines), and R8's VREF end drops straight onto the trunk.
- "Do not place vias between bypass capacitors and the device": C24 (100 nF) and C23 (1 uF) on AVDD, C25 on DVDD,
  each joined to its pin by a trace on F.Cu, ground vias on the far side.
- AVSS/DGND (5, 4) and A1/A0 (2, 1, address 0x40) pair up to a ground via each; RESET to R20 (pull-up).

## U10 ESP32-C6-WROOM-1 module, origin (108, 100)

![U10](u1.png)

Datasheet (WROOM-1 v1.4, section 9 peripheral schematic) and Espressif's ESP32-C6 hardware design guidelines
(section 1.4). Turned 180 degrees as on the board: antenna down (below pins 1/28), to overhang the board edge.
Block: U10, C39/C40, R40/C36, C31/C29.

- 3V3 (pin 2): 10 uF + 100 nF "close to the pin". C40 (100 nF) sits right at the pin, its ground pad on the pin 1
  ground trace (loop closed on F.Cu, via at its end); C39 (10 uF) further out on the same 3V3 trace, via in its
  ground pad. Everything stays above the pin 1 row, clear of the antenna end.
- EN (pin 3): the recommended RC delay, R40 10k to 3V3 and C36 1 uF to ground, both on the EN trace at the pin;
  C36's ground via sits in the space beside the unused pins 4-7.
- CC1/CC2 (pins 8/9): the 1 nF filter caps C31/C29 on the lines at the pin, ground pads turned toward the unused
  pins 7 and 10 with a via each, so both lines run straight on out toward J1 (U1, R1/R2).
- Ground: the 3x3 centre ground pads (EPAD, optional per the datasheet but better thermally) joined by a solid F.Cu
  fill with four vias between the pads; pins 1 and 28 to a via each.
- Not in the block (placed with what they serve): the left-column pull-ups (R19 LOAD_FAULT, the since-removed DRDY pull-up,
  R26/R25 I2C; the left column has no 3V3 of its own), the BTN parts R35/C34 with SW1, R43 with D2, the
  connector-side resistors R21-R23, R27, R28 at J6/J7, test points TP5, TP7, TP8.

## Small groups: connector parts, boot button, pull-ups, test points

![All blocks and the board at one scale](montage.png)

`hw/tools/montage.py` renders every block and the board (outline, fixed parts, pours hidden) at one scale, coloured
by netclass, for the placement review. Each net leaving a block has an arrow at its exit labelled with where it goes
(colour = destination), so a block's best rotation can be read off: its exits should face their destinations. The parts that belong to a fixed part or have no datasheet layout are laid out
as small groups in staging:

- J6 fan parts (40, 110), on J6's 2.54 mm pin pitch in its pin order (PWM, TACH, VFAN, GND top to bottom; the
  connector's pads would sit at x 40): R21 PWM and R22 TACH series resistors inline, R23 tach pull-up on the MCU side
  with a 3V3 via, C27 on VFAN with its ground via.
- J7 servo parts (55, 110), same idea (SIG, VSERVO, GND): R28 series, R27 pull-down on the connector side, C30
  100 nF then C32 100 uF on VSERVO, ground vias (in C32's pad).
- Boot button (20, 115): SW1 (the board is mounted upside down, so SW1 on F.Cu faces the paper-clip hole in the pan
  floor; free to move, the hole follows),
  C34 debounce and R35 pull-up on the BTN line, ground and 3V3 vias.
- Pull-ups (70, 115): R26 SDA, R25 SCL, R19 LOAD_FAULT and the DRDY pull-up (since removed) in U10's left-column order
  on one 3V3 via.
- Test points (50-58, 92-96, B.Cu): TP1, TP2, TP4, TP3 VBUS_F, 3V3, 3V3A, GND; TP8, TP7, TP5, TP6 EN, UART TX,
  RX, GND; vias in the GND pads. They are placed and routed LAST (bead minimeat-axk.5), on B.Cu wherever room is left, so they are not in the
  montage or the placement review.
- C42 (TMP117 bypass) goes right at U13's pins 5/4 (the no-copper area around U13 bans pours only, not tracks);
  R43 goes beside D2.

## On the board: placement and routing (axk.2-axk.5)

What changed from the staged blocks, and how the board is routed. The sections above are the blocks as designed.

- **Stack:** F.Cu signals; In1 solid GND (the reference for F.Cu, never cut); In2 a 3V3 plane (`3V3_In2_plane`, over
  the In2 ground pour; the TMP117 corner is left out to keep the sensor isolated) carrying the power and the few signal
  tracks below; B.Cu GND pour with the slow crossings and the test points.
- **GND stitching:** the F.Cu and B.Cu pours are within 5 mm of a GND via everywhere except under the back-silk QR
  code (6.9 mm at its centre; `qr_quiet_zone_in_silk` keeps vias 0.3 mm off its quiet zone, and In1 is solid under
  it). Probe strip: a via beside each jack's GND pad 7 at (jack x - 2.9, 8.7), the same on every jack, and four
  between the pairs. Under U10's body: a column each side of the QR code and a row below it, clear of the antenna end
  (y >= 50). Pads the pour reaches with one thermal spoke (U1, U2, U3, C23, U5, U7, R3, J7; each has its own track
  or via) are allowed by name in `gnd_pad_one_spoke`.
- **USB pair:** F.Cu only, 0.27/0.23 mm, from U1 east under U1, down the x 17.6/18.1 column, under U8, into U10 pins
  14/13. It splits the board, so every slow signal that has to cross it does so on B.Cu or In2. J1's fan-out and U1
  are in the U1 section above; the VBUS pads drop into an In2 VBUS_RAW pour feeding D1. If those crossings ever get
  worse, moving J1 to the right side (enclosure change) would remove them.
- **Fan and servo switches:** U7's block sits in U12's old spot (beside VIN_F, bridged on F.Cu). U12's block is turned
  90 degrees beside J7 (output column into C30/C32/J7, EN toward U10 pin 19); VBUS_F reaches it along the board edge
  under the J6/J7 housings. U10's west pins 16-19 run straight out to R21, R22/R23, R28 and U12. VFAN hops on B.Cu into
  J6 pin 2.
- **Pull-ups:** the DRDY pull-up is gone: DRDY uses the ESP32's internal pull-up (`board.rs`). R26/R25 sit beside U9 on the
  U8 -> U9 I2C run; R19 (LOAD_FAULT) beside J6. SDA/SCL are swapped on U10 (SCL pin 20/GPIO22, SDA pin 21/GPIO23) so
  U8's three lines reach U10 on B.Cu without crossing.
- **In2:** VBUS_F trunk VIN_F -> FB1/U5 (1 mm), 3V3A spur U6 -> U8/FB2, BTN (SW1 -> U10 pin 15) under the module,
  U13's I2C branch (kept above U10's antenna keepout).
- **B.Cu:** U8 SCL/SDA/DRDY to U10's west pins, FAN_EN (U7 -> pin 12), CC1/CC2 (R1/R2 -> pins 8/9), LOAD_FAULT
  (U7, R19, U12, U10 pin 26), LED (pin 11 -> R43), U13's 3V3 hop. Under-module vias sit 0.8 mm inside U10's pad rows.
- **Mechanical:** H1-H3 (2.7 mm NPTH) at the enclosure's standoffs; every route keeps out of their 2.75 mm standoff
  rings on F/B. Fiducials FID1-3 on the board; JLC's tooling holes are on the panel rails (`hw/tools/fab.py`).
- **Test points (B.Cu):** TP1 VBUS_F, TP2 3V3, TP3 GND at U5; TP4 3V3A at U6; TP7 TX, TP5 RX, TP6 GND just west of
  U10's pins (UART through under-module vias); TP8 EN beside R40. I2C bench access (minimeat-72p):
  TP10 SCL (12.75, 37.6) and TP9 SDA (12.75, 40.87) west of the module's pins 20/21, each
  on a B.Cu stub from the pin's via, outside the back-silk QR square; labelled SCL/SDA in back silk like the others.
  There is no room for a Qwiic connector (minimeat-ehs).
- **Servo current sense (minimeat-55j, 2026-10-15):** room was made beside U12 by raising J6 and J7 4.0 mm along the
  rear edge (R27, R28, C30 and C32 with J7; the enclosure's `Pcb.kk` followed). R21 and R22 stay where they were and J6
  reaches them by 45 degree stubs, because moving them put FAN_PWM through H1's standoff ring. C27 moved into the
  pocket between R21/R22 and R23, fed from the VFAN B.Cu run by a via: in the header column it starved J6 pin 1's
  thermal. C5 (100 uF) moved beside U4's output, C18 up 0.2, VIN_F shortened to clear J6 pin 4 and the edge VBUS_F run
  extended into it; H1 moved to (12.05, 28.5) to clear J6's back-silk labels (`Pcb.holes` followed) and FID2 to
  (37.25, 14.25), between J4 and J5. The staged block went in turned 90 degrees from SBOS793H figure 8-11, the same
  topology: R39 stands vertical against the U12/C33/C35 column (VSERVO pad up, VSERVO_SW pad down), U11 at rotation 0
  beside it so IN- and IN+ face the shunt with straight, equal 0.6 mm sense lines into the pads' inner halves, power
  entering the pads from their outer ends. VSERVO climbs a 0.9 mm gap between C32 and C33 into C32's pad (C32's
  ground via moved into its pad). C37 sits against VS/GND/REF with its own 3V3 and GND vias; OUT escapes under the
  package body to R41, C38 at R41's far end, and SERVO_ISENSE runs 10 mm on In2 to U10 pin 27 (GPIO2, swapped with
  ADC_DRDY in minimeat-9jn; DRDY went on B.Cu from U8 to pin 6; since minimeat-098 it is not wired, see the ring block below). Done with KiCad closed through its python API;
  DRC: no errors, nothing unconnected.

## The probe rings: U3, R29-R34, R36, R37 (minimeat-098)

The jacks' rings (pad 4, `RING1`-`RING4`) go to the module's pins 7, 6, 5, 4 (GPIO7-4, `RING_IO1`-`RING_IO4`, ring 1 on pin 7). Placement: the four rows of a 1k series resistor and a 4.7k pull-up at the module's pins (y = 42.14, 43.41, 44.68, 45.95 mm, the pins' own pitch), a 3V3 bar on the pull-ups' east pads that ends on R35's 3V3 pad. The rings share the tips' ESD arrays (U2, U3, above; U3 first sat alone at the top of the ring bundle). From each array's ring via (y 17.0) the bundle is on B.Cu: rings 1 and 2 run east at y 19.0 and 17.0 and rings 3 and 4 drop at x 29.7 and 31.2, each onto its own 45 degree line (nested, no crossings), then south in a 0.5 mm-pitch corridor at x 37.7-39.2 between the stitching vias and the 3V3 via at (37.0, 31.95), and in to a via in each pull-up's west pad (the ring node). From each pin the 1k is reached on F.Cu; the outer rows kink toward the middle to clear the capacitors' ground pads, the inner two run straight. The rows are symmetric about y = 44.04; the whole block is mirror-symmetric in its pairs (rows 1/4 and 2/3). Tip and ring of each jack run together to its array, 10-24 mm.

Moved for it: FID2 to (42.2, 12.7), FID3 to (44.3, 41.0), TP8 (EN) to (36.2, 47.25) with its label, the BTN trace on In2 off y = 42.35 to y = 42.775. References of U3, R29-R34, R36, R37, C34, C1 and SW1 are hidden (silk). Done with KiCad closed through its python API; DRC: no errors, nothing unconnected, the same lint-only warnings as before.
