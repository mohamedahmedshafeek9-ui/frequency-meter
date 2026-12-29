# Auto-Ranging Frequency Meter

An auto-ranging digital frequency meter, built two ways for the ICs course (Faculty of Engineering, Cairo University):

| | Version A: Discrete logic | Version B: ATmega32A |
|---|---|---|
| Brain | 19 ICs, all HC family (CD4511 drivers), no firmware | ATmega32A, 16 MHz |
| Display | Four 7-segment digits plus Hz / kHz / MHz LEDs | 16x2 LCD with I2C backpack |
| Range | Designed for 1 Hz to 10 MHz | 0.25 Hz to 8 MHz |
| Auto-ranging | Hardware (up/down counter picks the gate time) | Firmware (probe, then count or time one period) |
| Status | Built on breadboard and PCB | Built on breadboard and PCB |

![Discrete PCB](images/pcb-discrete.jpg) ![ATmega PCB](images/pcb-atmega.jpg)

## How it works

A frequency meter counts input pulses during a known gate time:

```
frequency = pulses counted / gate time
```

With four digits the display holds up to 9999 counts, so the meter picks a gate time that keeps the reading in range:

| Gate time | Full scale (4 digits) |
|---|---|
| 1 s | 9.999 kHz |
| 0.1 s | 99.99 kHz |
| 10 ms | 999.9 kHz |
| 1 ms | 9.999 MHz |

## Version A: discrete logic

Block diagram: `images/block-diagram.png`

1. **Time base:** a 10 MHz crystal oscillator feeds 74HC390 dividers (1 MHz down to 1 Hz). A 74HC151 8-to-1 multiplexer picks one tap (1 Hz, 10 Hz, 100 Hz, 1 kHz, 10 kHz, 100 kHz, 1 MHz, 10 MHz) using select lines AUTO0 to AUTO2. A 74HC74 D flip-flop turns it into a clean gate (Q and Q-bar). The divider reset pins are tied to GND so the chain runs freely.
2. **Input:** a potentiometer attenuator, then a 74HC14 Schmitt trigger that squares the signal. A 74HC08 AND gate passes pulses only while the gate is open.
3. **Counters:** four BCD decade counters (74HC390), falling-edge clocked and cascaded. All master-reset pins come from the CLEAR signal.
4. **Auto switch:** the four bits of the top digit go to a 74260 (dual 5-input NOR, one input at GND). Top digit zero means the reading is too small, so the gate gets 10x longer. Overflow (top digit falls from 1 to 0) is inverted into a rising edge, through a D flip-flop, for the UP input, so the gate gets 10x shorter. A 74HC193 up/down counter steps the range; its outputs O0 to O2 drive the multiplexer select lines and the decimal point block.
5. **Clear and latch:** one 74HC123 (two one-shots) sets the order. When the gate closes, the first one-shot freezes the display decoders so the number holds. Then the second one-shot sends CLEAR to the counters and resets the auto-range flip-flop. The next gate then opens. Latch always happens before clear.
6. **Decoders and display:** four CD4511 BCD-to-7-segment decoders drive four common-cathode displays. A single resistor on the shared cathode was tested and works (brightness varies slightly with the number of lit segments).
7. **Decimal point and unit LEDs:** a 74HC238 decoder driven by O0 to O2, plus diodes, places the decimal point and lights Hz, kHz or MHz.
8. **Power:** 9 V input with a switch, a linear 5 V regulator, 100 nF decoupling on every IC, unused inputs tied to GND and unused outputs left open.

### Parts list (19 ICs)

| IC | Qty | Role |
|---|---|---|
| CD4511 | 4 | BCD to 7-segment decoder and driver |
| 74HC390 | 6 | Dividers and BCD counters |
| 74HC74 | 1 | Gate and auto-range D flip-flops |
| 74HC08 | 1 | Gating AND |
| 74HC04 | 1 | Inverter |
| 74HC123 | 1 | Latch and clear one-shots |
| 74HC193 | 1 | Up/down range counter |
| 74HC238 | 1 | Decimal point and LED decoder |
| 74HC151 | 1 | Gate-time multiplexer |
| 74260 | 1 | 5-input NOR, top-digit zero detect |
| 74HC14 | 1 | Schmitt trigger input |

Other parts: 10 MHz crystal oscillator (4-pin), four common-cathode 7-segment displays, 5 V regulator, potentiometer, BNC socket, push button, 12 small-signal diodes, 3 LEDs, DIP sockets, battery holder, resistors (150 ohm x1, 2 kohm x2) and capacitors (100 nF x9, 10 nF x2). A spreadsheet is in `docs/parts-list.xlsx`.

## Version B: ATmega32A

- ATmega32A with a 16 MHz oscillator can on XTAL1, a 74HC14 Schmitt trigger, an input potentiometer, a 5 V regulator, and a 16x2 LCD on I2C (backpack address `0x27`, use `0x3F` for some backpacks).
- The input goes to **PB1 (T1)** for pulse counting and **PD2 (INT0)** for period timing. The LCD uses **PC0 (SCL)** and **PC1 (SDA)** through the hardware TWI.
- The oscillator is an external clock, so set the fuse bits to external clock (CKSEL = 0000) or the chip will ignore XTAL1.

**Firmware logic**

1. A 100 ms probe counts pulses on Timer1.
2. At 1000 pulses or more (10 kHz and above), **High Gate** mode counts for 1 s and shows kHz or MHz.
3. Below 10 kHz, **Low Period** mode times one period between two INT0 rising edges (Timer1 prescaler 64, 4 us per tick), so frequency = 1 / period, shown with millihertz resolution. It times out after about 4 s.
4. Timer1's external clock input is limited to half the CPU clock, so the upper limit is 8 MHz.

Firmware source: `firmware/main.c` (add yours here). Build with `avr-gcc -mmcu=atmega32 -DF_CPU=16000000UL -Os main.c -o main.elf`.

## Schematics and PCBs

KiCad schematics, one sheet per block, are in `schematics/`. PCB photos are in `images/`.

## Using it

1. Power with 9 V (the regulator makes 5 V) and switch on.
2. Connect the signal to the BNC input and the ground clip to the circuit ground.
3. Large signals: turn the potentiometer down until the reading is stable. Small signals below roughly 1.5 V peak-to-peak may not cross the Schmitt trigger thresholds and will read zero.
4. Never exceed the supply range at the input (about 0 V to 5 V at the Schmitt trigger).

## Results

Observed on hardware: `3.521 kHz` in Low Period mode (ATmega PCB) and `5.003 MHz` in High Gate mode (ATmega breadboard).

| Generator setting | Meter reading | Error |
|---|---|---|
| [fill in] | [fill in] | [fill in] |

## Known limitations

- Every counter has a plus or minus 1 count error (plus or minus 1 / gate time in Hz), which is largest in the shortest gates.
- The discrete version uses ripple counters, whose propagation delay limits the top frequency.
- Weak signals are not read, because there is no built-in amplifier by design.

## Repository layout (suggested)

```
images/       photos and block diagram
schematics/   KiCad sheets and exports
firmware/     main.c for the ATmega32A
docs/         parts-list.xlsx, timing diagram, notes
```

## Team

[Team names]. Course: ICs, Faculty of Engineering, Cairo University.

## License

[Choose a license]
