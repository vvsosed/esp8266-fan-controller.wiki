*Generated from `docs/board/board.html` by `docs/board/wiki.py`: edit `data.py` in the repository, not this page. The [interactive version](https://vvsosed.github.io/esp8266-fan-controller/board/board.html) hides and shows the wires and chains per net, or one wire at a time.*

*diymore 5 × 7 cm ESP-12 prototype board · ESP8266 fan controller*

Where every part of the three-fan controller goes on the board, and which holes to bridge and wire on the back. The grid is 26 columns (A–Z, left to right) by 18 rows (1–18, top to bottom), 2.54 mm apart; A1 is the top-left corner by the mounting hole, so `F3` is the hole the board labels RST.

## What this plan assumes

- **A bare ESP-12F module** on the centre footprint, not the D1 mini. The board has no regulator, no USB and no boot-strap resistors, so this plan adds them: pull-ups on EN, RST and IO0, a pull-down on IO15, two buttons, a serial header, and a Mini-360 buck module trimmed to 3.3 V. The firmware and its pins stay as they are.
- **Every hole is isolated.** Each module pin is routed to exactly one hole, the one beside its label: F3–F10 on the left, T3–T10 on the right, K13–P13 under the module for the six flash pins. Nothing else on the board is connected to anything.
- **The back carries an unused ESP-32 footprint.** Its bare pads are tied to the holes drawn with a yellow ring (column F rows 2–12, column T rows 2–15, H13, H14 and J13–R13). The plan keeps 12 V off those holes and uses insulated wire wherever a wire crosses the back of the module area.

## Top side: parts

![Top side: parts](board-top.svg)

*Legend: plated hole · flash pin, never solder · has a stub to an ESP-32 pad on the back · Standing resistors and the diode are drawn as a disc on the hole that takes the lower lead, with the bent upper lead arcing to its hole. · Q3 is seen from above: the grey strip is its metal tab (drain), facing the fan headers. Its printed face looks at the module, so read from the module side its legs are G, D, S left to right, the datasheet's 1-2-3, which on the grid is K, J, I.*

Larger pads at U11, U16, Z11 and Z16 plus the one between W10 and X10 belong to the unused relay footprint. They are ordinary pads: the ground ring runs through Z11 and Z16 and row 16 through U16, and Z11 also takes the Mini-360's OUT− pin. U11 is where a bulk capacitor would go if one is ever needed; the COM pad stays bare under the module.

## Back side: chains and wires

Drawn as seen from the top, through the board, so left stays left. A **chain** is tinned bare wire or a run of solder bridges between neighbouring holes; a **wire** is insulated hookup wire. The Mini-360 sits on the top side over W5–Z11, so only its four pins show here.

![Back side: chains and wires](board-back.svg)

## Parts and where they go

| Ref | Part | Holes | Note |
|---|---|---|---|
| **U1** | ESP-12F Wi-Fi module | centre footprint | Solder on the footprint, antenna toward the top edge |
| **R1** | 10 kΩ resistor | `F3` RST, `E3` 3V3 | RST pull-up |
| **R2** | 10 kΩ resistor | `F5` EN, `E5` 3V3 | EN (CH\_PD) pull-up; the module won't start without it |
| **R3** | 10 kΩ resistor | `F6` IO16, `E6` 3V3 | IO16 pull-up: keeps the 12 V switch on during boot and reset |
| **R4** | 10 kΩ resistor | `F7` IO14, `E7` 3V3 | Fan 3 tach pull-up |
| **R5** | 1 kΩ resistor | `E13` IO12, `E12` Q1 base | PWM base resistor, standing below C1; IO12 reaches E13 by wire |
| **R6** | 4.7 kΩ resistor | `D11` IO16, `C11` Q2 base | Switch base resistor; IO16 reaches D11 by wire. Kept away from the RST button: a RST–IO16 bridge would reset the board every time the fans switch off |
| **R7** | 10 kΩ resistor | `T5` IO5, `U5` 3V3 | Fan 1 tach pull-up |
| **R8** | 10 kΩ resistor | `T6` IO4, `U6` 3V3 | Fan 2 tach pull-up |
| **R9** | 10 kΩ resistor | `T7` IO0, `U7` 3V3 | IO0 pull-up: boots from flash |
| **R10** | 4.7 kΩ resistor | `T8` IO2, `U8` 3V3 | 1-Wire pull-up; also holds IO2 high at boot |
| **R11** | 10 kΩ resistor | `T9` IO15, `U10` GND | IO15 pull-down: boots from flash |
| **R12** | 10 kΩ resistor | `G15` gate, `H15` +12 V | MOSFET gate to source, standing in G15 one hole clear of Q3's body; the gate reaches G15 by wire from L14. Its bent upper lead drops into H15 right at Q3's rear corner, where the metal tab (drain) is: slide a sleeve of insulation over that lead, bring it into H15 slanting in from the G side, and keep it off the tab. A touch there joins drain to source and quietly defeats the switch. Lean its body toward H: Q4 stands one hole to its left |
| **R13** | 10 kΩ resistor | `E15` flow, `E14` Q4 base | Flow meter base resistor, standing in E15, bridged to the header's signal pin at D15; its upper lead bends up into E14, bridged to Q4's base. Lean its body toward row 16, away from Q4's rounded back. The meter's pulses swing to its 12 V supply, so they only ever reach Q4's base through this |
| **R14** | 10 kΩ resistor | `F9` IO13, `E9` 3V3 | Flow pull-up on IO13, standing in the R1–R4 row; Q4 pulls the pin low on every pulse |
| **C1** | 100 nF ceramic capacitor | `F11` 3V3, `F12` GND | Ceramic, 2.54 mm pitch, right under the module's 3V3 pin; a 5 mm-pitch part would lean on R5 below it |
| **U2** | Mini-360 DC-DC buck module | `W5` +12 V, `Z5` GND, `W11` 3V3, `Z11` GND | DSN Mini-360 3 A buck (MP2307), trimmed to 3.3 V on the bench before it goes in. IN end toward the top edge: IN+ in W5, IN− in Z5, OUT+ in W11, OUT− in Z11, so both GND pins sit in the Z ground ring. Check that before the ring is soldered: component side up, IN end up, the two pads that read 0 Ω to each other are the grounds and must be over column Z. If they are over W, turn the module round: IN+ is then at W11 and OUT+ at W5, so feed 12 V to W11 and start the 3.3 V chain from W5 (W5–V5–U5) instead. Its pads are 15.24 mm apart along the module, six pitches, which fits W5–W11, but 9.144 mm across, where W to Z is 7.62 mm: each pad sits 0.76 mm outside its hole, too far for straight header pins. Solder a stiff wire stub (a resistor lead offcut) into each pad, bend each pair 0.76 mm inward and drop the four stubs into the holes. The relay's bare COM pad under it (between W10 and X10) stays empty. Don't touch the trimmer once the ESP-12F is powered |
| **D1** | 1N5819 Schottky diode | `P16` GND, `P17` +12 V sw | Standing in P16 on the ground row, between the Fan 2 and Fan 3 headers; the stripe end (cathode) bends into P17 on the +12 V sw bus |
| **Q1** | 2N3904 NPN transistor | `Y13` C, `Y14` B, `Y15` E | PWM driver. C-B-E from top to bottom, C in Y13: a 2N3904 reads E-B-C with its flat face toward you and the legs down, and with the flat face toward the board's right edge that order runs from the bottom edge up |
| **Q2** | 2N3904 NPN transistor | `V13` C, `V14` B, `V15` E | 12 V switch driver; same orientation as Q1, C in V13 |
| **Q4** | 2N3904 NPN transistor | `F13` C, `F14` B, `F15` E | Flow meter level shifter: the meter runs on 12 V and its pulses swing that high, so they drive this transistor's base through R13 and its collector pulls IO13 low, against R14. Same orientation as Q1, C in F13; the collector reaches the module's IO13 pin at F9 by wire up column F. Its emitter sits on the row-16 ground ring. F12 beside it is C1's ground and an ESP-32 stub: keep solder off the F12–F13 gap |
| **Q3** | IRF9540N P-channel MOSFET | `I14` S, `J14` D, `K14` G | Standing upright, printed face toward the module, metal tab (drain) toward the fan headers. Seen from the printed face with the legs down the legs are 1 G, 2 D, 3 S left to right, as the datasheet numbers them; turned to face the module that puts S in I14 and G in K14. So the flash pin K13 only ever has the 10 kΩ-fed gate beside it, never the raw 12 V, and the tab stands over row 15, where nothing it could touch would be harmed. Leave 3 mm of lead under the body. Before it goes in, lay Kapton over H15–L15 behind it and over H13–P13 and H14 in front: the flash pins and the stubs that its bare leads would otherwise face. Keep it upright; folded toward the fan headers, its tab would lie on the row-16 ground ring |
| **SW1** | RST tactile switch | `D2` RST, `D5` RST, `B2` GND, `B5` GND | 6 × 6 mm tact; two taps open the setup AP. Its pins that are joined inside the switch are the pair 6.5 mm apart: set those along the column, D2–D5 and B2–B5, so pressing it joins D to B. Turned 90°, it would hold RST at ground for good |
| **SW2** | FLASH tactile switch | `D7` IO0, `D10` IO0, `B7` GND, `B10` GND | 6 × 6 mm tact under the RST button, joined pairs along the column again, D7–D10 and B7–B10; hold it while tapping RST for the first serial flash |
| **J1** | serial 3-pin header | `T2` TX, `U2` RX, `V2` GND | 3-pin header; TX is the module's TXD and goes to the adapter's RX |
| **J2** | 12 V in screw terminal | `B13` +12 V, `B15` GND | 5.08 mm screw terminal, wire entry toward the left edge |
| **J3** | Fan 1 4-pin fan header | `D18` GND, `E18` +12 V sw, `F18` tach 1, `G18` PWM | 4-pin fan header, latch toward the bottom edge, pin 1 (GND) on the left. A genuine Molex 47053 housing has a locator peg behind pin 2 that misses this grid: clip it, or use the peg-less clones. The plug hangs about 10 mm past the edge |
| **J4** | Fan 2 4-pin fan header | `K18` GND, `L18` +12 V sw, `M18` tach 2, `N18` PWM | 4-pin fan header, same orientation as Fan 1 |
| **J5** | Fan 3 4-pin fan header | `R18` GND, `S18` +12 V sw, `T18` tach 3, `U18` PWM | 4-pin fan header |
| **J6** | DS18B20 3-pin header | `W17` 3V3, `X17` DQ, `Y17` GND | 3-pin header for the inlet sensor's lead: VDD, DQ, GND left to right. Mark pin 1: a reversed plug swaps the sensor's supply. GND sits in Y17, the pin nearest the Z18 mounting hole, so a screw head that reaches it does no harm; a nylon screw or an M3 socket-head screw there keeps clear of it anyway. Which sensor is the inlet is a firmware setting (Swap on the page), so the two sensors may go on either header |
| **J7** | flow 3-pin header | `D13` +12 V, `D14` GND, `D15` flow | 3-pin header for the flow meter, standing in column D flush against J2's body: +12 V, GND, signal from top to bottom, the meter's red, black and yellow wires. Mark pin 1: reversed, the plug puts 12 V on the meter's output pin. Its 12 V comes off J2's own terminal at C13, not the switched rail, so it counts with the fans off. The bridge D13–E13 would put 12 V on IO12: leave that gap clean |
| **J8** | DS18B20 2 3-pin header | `W3` 3V3, `X3` DQ, `Y3` GND | 3-pin header for the outlet sensor's lead, same pin order as J6, in row 3 beside the serial header and above the Mini-360, whose body starts at row 4.4. Mark pin 1. It cannot sit under J6 at W18–Y18: Y18 lies under the Z18 screw head |

### Shopping count

| Qty | Part | Refs |
|---|---|---|
| 1 | ESP-12F Wi-Fi module | U1 |
| 11 | 10 kΩ resistor | R1, R2, R3, R4, R7, R8, R9, R11, R12, R13, R14 |
| 1 | 1 kΩ resistor | R5 |
| 2 | 4.7 kΩ resistor | R6, R10 |
| 1 | 100 nF ceramic capacitor | C1 |
| 1 | Mini-360 DC-DC buck module | U2 |
| 1 | 1N5819 Schottky diode | D1 |
| 3 | 2N3904 NPN transistor | Q1, Q2, Q4 |
| 1 | IRF9540N P-channel MOSFET | Q3 |
| 1 | RST tactile switch | SW1 |
| 1 | FLASH tactile switch | SW2 |
| 1 | serial 3-pin header | J1 |
| 1 | 12 V in screw terminal | J2 |
| 1 | Fan 1 4-pin fan header | J3 |
| 1 | Fan 2 4-pin fan header | J4 |
| 1 | Fan 3 4-pin fan header | J5 |
| 1 | DS18B20 3-pin header | J6 |
| 1 | flow 3-pin header | J7 |
| 1 | DS18B20 2 3-pin header | J8 |
| 1 | 12 V supply | sized for the fans plus 0.5 A |
|  | hookup wire: 0.5 mm² for the 12 V paths, 0.25 mm² or wire-wrap wire for signals; tinned bare wire for the chains |  |

## Chains on the back

Neighbouring holes joined with bare wire or solder. Ground forms a ring: column A, row 16 and column Z, plus row 12 on the right (T12–Z12), tied to the module's GND pin at T10. 3.3 V runs down column E on the left, fed from F10, and on the right from the Mini-360's OUT+ at W11 along V11–V8 to U8–U5; the 0.25 mm² wire along row 11 joins the two sides. The flow header's ground runs under J2's body, D14–C14–B14, to the terminal's own GND pin at B15; the outlet header's ground at Y3 joins the Z ring.

| Net | Chains |
|---|---|
| 3V3 | `F10`–`E10`; `F10`–`F11`; `E3`–`E4`–`E5`–`E6`–`E7`–`E8`–`E9`–`E10`; `U5`–`U6`–`U7`–`U8`; `U8`–`V8`; `W11`–`V11`–`V10`–`V9`–`V8` |
| GND | `A2`–`A3`–`A4`–`A5`–`A6`–`A7`–`A8`–`A9`–`A10`–`A11`–`A12`–`A13`–`A14`–`A15`–`A16`; `A16`–`B16`–`C16`–`D16`–`E16`–`F16`–`G16`–`H16`–`I16`–`J16`–`K16`–`L16`–`M16`–`N16`–`O16`–`P16`–`Q16`–`R16`–`S16`–`T16`–`U16`–`V16`–`W16`–`X16`–`Y16`–`Z16`; `Z2`–`Z3`–`Z4`–`Z5`–`Z6`–`Z7`–`Z8`–`Z9`–`Z10`–`Z11`–`Z12`–`Z13`–`Z14`–`Z15`–`Z16`; `T12`–`U12`–`V12`–`W12`–`X12`–`Y12`–`Z12`; `T10`–`U10`; `T10`–`T11`–`T12`; `B5`–`A5`; `B7`–`A7`; `V2`–`W2`–`X2`–`Y2`–`Z2`; `B15`–`A15`; `D18`–`D17`–`D16`; `K18`–`K17`–`K16`; `R18`–`R17`–`R16`; `Y17`–`Y16`; `V15`–`V16`; `Y15`–`Y16`; `F15`–`F16`; `D14`–`C14`–`B14`–`B15`; `Y3`–`Z3` |
| TX | `T3`–`T2` |
| RX | `T4`–`U4`–`U3`–`U2` |
| gate | `K14`–`L14` |
| +12 V | `I14`–`I15`; `I15`–`H15`; `B13`–`C13`; `C13`–`D13` |
| +12 V sw | `O17`–`P17`; `P17`–`Q17` |
| Q4 base | `E14`–`F14` |
| flow | `D15`–`E15` |

## Wires on the back

"Thick" means 0.5 mm² for the 12 V paths. Everything else can be thin wire-wrap wire. A wire that lands on a hole which already holds a lead is soldered to that joint. O17 takes two thick wires, from J14 and on to Fan 1, and T8 two thin ones, the DQ lines from both sensor headers. C13 is covered by J2 on the top side, so its wire to W5 goes in before the terminal does. The IO13 wire runs up column F from Q4's collector at F13 to the module pin at F9, over the F10–F12 pads.

| Net | From | To | Note |
|---|---|---|---|
| RST | `D5` | `F3` | thin |
| IO0 | `T7` | `D7` | thin, under the module |
| 3V3 | `W11` | `F11` | 0.25 mm², along row 11 just below the module; it carries the ESP's current |
| GND | `F12` | `T11` | thin, under the module; C1's only ground, keep it |
| IO16 | `F6` | `D11` | thin |
| Q2 base | `C11` | `V14` | thin, under the module |
| IO12 | `F8` | `E13` | thin |
| Q1 base | `E12` | `Y14` | thin, under the module |
| gate | `V13` | `L14` | thin |
| gate | `L14` | `G15` | thin, under Q3 |
| +12 V | `B13` | `I15` | thick |
| +12 V | `C13` | `W5` | thick, across the back under the module |
| +12 V sw | `J14` | `O17` | thick; O17 also takes the Fan 1 wire, twist the two ends together |
| +12 V sw | `O17` | `E18` | thick |
| +12 V sw | `P17` | `L18` | thick |
| +12 V sw | `Q17` | `S18` | thick |
| PWM | `Y13` | `U18` | thin |
| PWM | `U18` | `N18` | thin |
| PWM | `N18` | `G18` | thin |
| tach 1 | `F18` | `T5` | thin, under the module |
| tach 2 | `M18` | `T6` | thin, under the module |
| tach 3 | `T18` | `F7` | thin, under the module |
| DQ | `X17` | `T8` | thin |
| 3V3 | `W17` | `V8` | thin |
| DQ | `X3` | `T8` | thin; T8's pad then carries two wires, twist the two ends together |
| 3V3 | `W3` | `V9` | thin; V9 is a bare pad of the right 3.3 V chain |
| IO13 | `F13` | `F9` | thin, up column F over the F10–F12 pads; Q4's collector to the module's IO13 pin |

## Power

12 V comes in at J2 and goes two ways: a thick wire to I15, bridged to the MOSFET's source at I14, for the fans, and another across the back to the Mini-360's IN+ at W5. Both of the module's GND pins sit in the Z ground ring. Its OUT+ at W11 heads the right 3.3 V chain down to V8 and U8, where the tach pull-ups hang, and a 0.25 mm² wire along row 11, just below the module, carries it to F11, C1 and the module's 3V3 pin. The flow meter is the third 12 V branch: one bridge from C13 to its header pin at D13, on the terminal's side of the MOSFET, so it keeps counting while the fans are switched off. Its pulses come back swinging to 12 V and reach IO13 only through R13 and Q4, which invert them against R14's pull-up; the firmware counts edges, so the inversion costs nothing. Nothing on this board needs 5 V.

The Mini-360 is trimmed to **3.3 V** on the bench before it is soldered in: its trimmer can be anywhere up to the input voltage, and the ESP-12F dies above 3.6 V. Its pads are 15.24 × 9.144 mm apart, six pitches along but 1.5 mm wider than W–Z across, so it stands on four short wire stubs rather than straight header pins, as its note says. There is no bulk capacitor on 3.3 V: the module's own output ceramic does that job 15 mm from the ESP's pins, and C1 sits right under its 3V3 pin, with the F12–T11 wire as its only ground. If the board ever resets during Wi-Fi bursts, a 100 µF electrolytic goes in at U11 (+) and U12, with one bridge U11–V11; the V11/V12 holes themselves are too close to the Mini-360's body for a 5 mm can.

## Order of work

1. Chains on the back first, while the board is bare: the ground ring as tinned 0.5 mm bare wire, not bridges alone, because the fans' return current flows through it; then row 12 on the right, the two 3.3 V columns, the +12 V sw bus O17–Q17, the flow header's ground run D14–B15, T3–T2 and the RX run. Leave the W11–V11 bridge open for now, and the W11→F11 wire until step 5. Before the Z column: hold the Mini-360 over W5–Z11, component side up, IN end up, and check that the two pads over column Z read 0 Ω to each other. If the tied pair is over W, turn it round and swap the feeds as its note says.
2. The ESP-12F on its footprint. Check each pad for bridges with a loupe.
3. Resistors, C1, D1, the transistors, then the switches and headers. Kapton over H13–P13, H14 and H15–L15 goes down before Q3, and R12's upper lead gets its sleeve; lean R12 toward H15, since Q4 stands in the next hole. The thick wire from C13 to W5 goes in before the terminal, because J2 covers C13. J7 stands flush against J2's body: terminal first, then the header.
4. The Mini-360: feed it 12 V on clip leads and turn its trimmer until OUT reads 3.3 V. Solder a stiff wire stub into each of its four pads, bend them 0.76 mm inward to meet the holes, and solder it in. Put 12 V on J2, check that W11 reads 3.3 V, and only then bridge W11–V11; the W11→F11 wire follows with the others.
5. Wires last, shortest first. Tie the long ones under the module down with a dab of hot glue.

## Before the first power-up

- Q3 checked with a multimeter before soldering, printed face toward you, legs down. Short the three legs together first to discharge the gate. Diode mode, red probe on the middle leg and black on the right leg, reads about 0.5 V; swapped, it reads open. The left leg reads open to both. The tab reads 0 Ω to the middle leg. That confirms G-D-S whatever a pinout picture says.
- No continuity between 3V3 and GND, nor between +12 V and GND.
- G15 to H15 reads 10 kΩ, not 0 Ω, and H15 to J14 reads open: R12's upper lead is clear of Q3's tab.
- W11 reads 3.3 V with 12 V on J2 before the W11–V11 bridge and the W11→F11 wire are made; after them, U8, V8 and F10 read 3.3 V too.
- With 3.3 V applied: EN, RST and IO0 read 3.3 V, IO15 reads 0 V, IO2 reads 3.3 V. So do IO13 at F9 and the outlet header's W3.
- With 12 V on J2: the flow header's D13 reads 12 V, D14 and D15 read 0 V. Touch D15 to D13 for a moment and F9 falls to 0 V: that is what every pulse from the meter does.
- Before the first flash, D0 (IO16) reads about 1.5 V, not 3.3 V: R3 and R6 form a divider onto Q2's base. Once the firmware runs, the pin sits at 3.3 V or 0 V. The fan +12 V pins read 12 V: the switch defaults to on.

## Bridges that would hurt

Pairs of neighbouring holes worth a second look with the loupe, because solder between them does more than stop the board working.

- **E4–F4**: 3.3 V onto the ADC pin, rated for 1 V.
- **E6–F6**, **E8–F8**: IO16 or IO12 tied hard to 3.3 V across its resistor; the pin fights the rail every time the firmware drives it low.
- **C11–D11**, **E12–E13**: across R6 or R5, a GPIO straight onto a transistor base.
- **D10–D11**: IO0 to IO16; **D10–E10**: IO0 held high, so FLASH stops working.
- **V11–V12**, **W11–W12**: 3.3 V into the row-12 ground chain, a short across the Mini-360's output. **W17–W16** is the same short at the sensor header.
- **H15–H16**, **I15–I16**: raw 12 V to ground. **O17–O16**, **P17–P16**, **Q17–Q16**: the switched rail to ground, through Q3 as soon as power is applied.
- **D13–E13**: raw 12 V onto IO12 through R5's lead hole, the end of the ESP. **D13–D14**: 12 V to ground at the flow header. **E13–E14**: IO12 onto Q4's base. **F12–F13**: IO13 held at ground, so the flow count stays at zero; harmless at boot.
- **W3–W4** with **W4–W5**: 12 V from the Mini-360's input onto the outlet sensor's 3.3 V pin, two bridges apart.

## First flash

The D1 mini's USB and auto-reset are gone, so the first flash goes through a 3.3 V USB-serial adapter on J1: adapter RX to J1 TX, adapter TX to J1 RX, grounds joined. Power the board from its own 12 V supply, not from the adapter.

1. Hold FLASH (SW2), tap RST (SW1), release FLASH.
2. `./build.sh --upload -p /dev/ttyUSB0` with the usual D1 mini FQBN; the ESP-12F has the same 4 MB flash.
3. Tap RST. From then on the browser OTA page works as before.

> Two taps on RST within the double-reset window open the setup AP, exactly as on the D1 mini.
