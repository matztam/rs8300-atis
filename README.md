# Simrad Shipmate RS8300 – reprogramming the ATIS and MMSI

On a **Simrad Shipmate RS8300** (inland VHF radio, built around 1999) the ATIS ID and – on the SOS/DSC version – the MMSI can be entered on the handset only once. After that they are locked, and according to the manual only an authorized dealer may change them. The dealer tool for this is no longer available.

This repository shows how to read and rewrite ATIS and MMSI directly in the radio's EEPROM with an **Arduino Uno** and a **SOIC-8 test clip**, without any soldering.

![RS8300 main board with the SOIC-8 clip on the NM93C46 EEPROM (U18), next to the socketed P87C51FB, wired to an Arduino Uno](docs/rs8300-eeprom-clip.jpg)

*The SOIC-8 clip sits on the NM93C46 (U18) just above and to the left of the socketed P87C51FB.*

> [!IMPORTANT]
> **Legal:** A radio may only transmit with the ATIS and MMSI assigned to the vessel by the responsible authority (in Germany: Bundesnetzagentur). These tools are meant for changing a radio to your **own, assigned** IDs, for example after a change of ownership or when installing a used radio.
>
> Use at your own risk. Make a backup before every change; the tool does this automatically.

> [!CAUTION]
> **SOS version:** As soon as a valid MMSI is stored, the red SOS key is armed. Pressing it three times sends a real DSC distress alert on channel 70. Never test it with an antenna connected.

## Summary

| Item | Location in the NM93C46 (64 × 16 bit, word addresses) |
|---|---|
| ATIS digits 1–4 | word **0x2E**, packed BCD |
| ATIS digits 5–8 | word **0x2F**, packed BCD |
| ATIS digits 9–10 | word **0x3D**, **high byte**, packed BCD (leave the low byte unchanged) |
| MMSI (9 digits + trailing 0) | words **0x14–0x1D**, one digit per word in the **high nibble of the low byte**; low nibble `F` |
| Serial number (10 digits) | words **0x14–0x1D**, one digit per word in the **high nibble of the high byte** |
| DSC/MMSI enable | word **0x3E**, high byte, **bit `0x08`** |

- The **serial number** in the EEPROM is the one printed on the unit's type plate (written there with a dot, e.g. `99xxxxx.xxx`), stored as ten digits without the dot. It is written at the factory and should never be changed; `atis.py` leaves it untouched. On both test units it starts with `99`, which may be the production year (1999) – unverified.
- **No checksum** protects ATIS or MMSI. Changed values are accepted at the next power-on.
- When the numbers are entered on the handset, the firmware stores them in exactly this format.
- Handset codes (as in the manual): **`E ↑ 83 E`** / **`E ↑ 93 E`** enter the **first** five digits of ATIS / MMSI, **`E ↑ 82 E`** / **`E ↑ 92 E`** the **last** five. **`E ↑ 88 E`** / **`E ↑ 98 E`** show the first five, **`E ↑ 87 E`** / **`E ↑ 97 E`** the last five. A 9-digit MMSI is shown with a trailing `0`.

Determined on two units (firmware label "017" on the 87C51, Dutch inland version with the channel sets INT, ZEE, RIJN and US; one without and one with SOS key) through targeted write tests and reading back on the handset. Other firmware versions might differ, so check with `dump` and `show` first.

## EEPROM map

**Verified** entries were confirmed by writing a value and checking the result on the radio. Everything else is an observation from dumps of the two units.

| Words | Content | Status |
|---|---|---|
| **0x00–0x13** and **0x1E–0x2D** | **Per-channel override table** (one word per channel). The firmware indexes it as `(0x1E + channel_index) & 0x3F`, so it wraps across these two ranges and deliberately **skips the MMSI block 0x14–0x1D**. Per slot: **high byte** = availability (`0xFF` = no override → use the built-in channel plan); **low byte, high nibble** = channel type (`0xF` = channel disabled, otherwise a type code 0–7); **low byte, low nibble** = flags (duplex/TX, checked against `0x0C`). Copying the two differing words from a unit with channel 31 (words 0x05 and 0x0F) made channel 31 available. | verified (channel enable); format confirmed in firmware |
| **0x14–0x1D** | **Serial number** (high byte, high nibble; matches the type plate) and **MMSI** (low byte, high nibble), one digit per word, low nibbles `F` | **verified** |
| **0x2E–0x2F** | **ATIS digits 1–8**, packed BCD | **verified** |
| 0x30–0x37 | **Configuration / calibration block.** Read at power-on into RAM; words 0x34–0x37 feed the DAC loader (power level, squelch span, band bits). Differ between units because the alignment differs. | firmware-confirmed |
| 0x38–0x3B | Calibration data, see below | partly verified |
| **0x3C** | **Low byte: last selected channel** (BCD). **High byte: channel-set / mode** – bits 1/2/3 of the active nibble drive the three band relays (P1.4/P1.5/P1.6) that select INT / ZEE / RIJN / US (see *Channel sets*). The firmware rewrites this byte at runtime, so it changes between dumps. It is **not** the squelch. | **verified** (low byte); mode decoded in firmware |
| **0x3D** | **High byte: ATIS digits 9–10**, packed BCD. Low byte: calibration (a constant, `0x16` on both units) – leave unchanged. | **verified** (high byte) |
| **0x3E** | **High byte, bit `0x08`: DSC/MMSI enable** (factory value `00` → MMSI functions show `error`). Low byte: calibration (see below). | **verified** |
| 0x3F | **Option / configuration bits**, not a checksum. The firmware reads individual bits (bit 0 feeds the enable gate, bit 2 a mode flag); it influences whether `E 1` may switch channel sets. Sum, XOR and common CRC16 variants were ruled out. | firmware-confirmed |

### Calibration values

Each unit carries a label with its factory alignment values (Filter 1–3 Sim/Dup, vco, VcoF, Sosm, Pwr.Hi, Pwr Low, Atism, Refosc, Mod, Af adj). Comparing the labels of two units with their dumps gave these matches – each one holds in **both** units:

| Byte | Value |
|---|---|
| 0x38 low byte, lower 6 bits | Filter1 Dup |
| 0x39 high byte, lower 5 bits | Filter2 Sim |
| 0x39 low byte, lower 6 bits | Filter1 Sim |
| 0x3B high byte, lower 6 bits | Pwr.Hi |
| 0x3B low byte, lower 6 bits | Pwr Low |
| 0x3E low byte, high nibble | Sosm |
| 0x3E low byte, low nibble | Atism |

The remaining values (Filter2/3 Dup, Filter3 Sim, Refosc, Mod, vco, VcoF, Af adj) are not stored literally and could not be located. **Do not erase the whole chip** – always keep your first full dump.

### Handset lock

- The manual's rule holds: once a number is entered and the radio has been switched off, it is fixed.
- **MMSI:** Handset entry works when the MMSI field is empty (`F` nibbles) **and** the DSC enable bit (0x3E, `0x08`) is set.
- **ATIS:** An empty ATIS field alone is not enough. Handset entry worked with the ATIS field empty **and** words 0x30–0x37, 0x3A, 0x3F, the low byte of 0x3D and the high bytes of 0x3C and 0x3E all set to `FF`. The minimal set was not determined reliably. Afterwards the original configuration has to be written back.
- **Writing ATIS and MMSI directly with `atis.py` is simpler and always works.**

### Channel sets

The Dutch inland version knows four channel sets:

| Mode | Channel plan |
|---|---|
| **INT** | International maritime VHF channels |
| **US** | US / Canadian channel plan (different duplex spacing) |
| **ZEE** | Dutch coastal / maritime ("zee" = sea) |
| **RIJN** | Rhine inland-waterway regime ("rijn" = Rhine) – **this is the mode that transmits the ATIS**, which is why the ATIS has to be programmed at all |

The active set is selected by the **high byte of word 0x3C**: bits 1, 2 and 3 of the active nibble drive three band relays (P1.4, P1.5, P1.6). The firmware keeps two relay patterns in that byte (a flag selects the high or low nibble), so a single byte encodes the set plus its sub-state. The names INT/ZEE/RIJN/US come from the authority's channel plan, not from the chip; the firmware only switches the relays and picks the matching channel overrides (table above). The start-up set also depends on several configuration bytes together (high byte of 0x3C, 0x3A, low byte of 0x3D, 0x3E, 0x3F). With the factory configuration both units started in INT and `E 1` was blocked (`ERROR`). Because the firmware rewrites the high byte of 0x3C at runtime, this byte changes between dumps.

## Hardware

- Arduino Uno or Nano (5 V)
- SOIC-8 test clip with an adapter to a breadboard or jumper wires
- Optional: multimeter

Inside the main unit:

| Part | Type | Purpose |
|---|---|---|
| U13 | 87C51FB, PLCC-44, socketed | microcontroller with firmware |
| **U18** | **NM93C46**, SO-8 | 1-kbit Microwire EEPROM, ORG tied to VCC, i.e. 64 × 16 bit |

U18 sits just above and to the left of the PLCC socket of the microcontroller (see the photo at the top).

## Wiring

| NM93C46 | Signal | Arduino |
|---|---|---|
| 1 | CS | D10 |
| 2 | SK | D13 |
| 3 | DI | D11 |
| 4 | DO | D12 |
| 5 | GND | GND |
| 8 | VCC | **5V** |
| 6 / 7 | ORG / NC | leave unconnected |

## Procedure

> [!WARNING]
> **Disconnect the 12 V supply** before connecting the clip. The Arduino then powers the EEPROM – and the board's whole 5 V rail – through pin 8.
>
> The **87C51 can stay in its socket**: powered this way it stays in its "off" state with its port pins only weakly pulled high, so the Arduino can drive the bus. Right after power-up it may access the EEPROM briefly, which is why `atis.py` discards the first read.
>
> **For every test on the radio, remove the clip completely.** With the clip (and the Arduino's 5 V) attached, the microcontroller does not get a clean power-on reset: it keeps its old state, ignores some EEPROM changes and may write stale values back. Results obtained with the clip attached are not reliable.

1. **Disconnect 12 V** and open the radio.
2. Measure the resistance between EEPROM pin 8 and pin 5 to rule out a short.
3. Attach the clip (mind pin 1) and wire it as shown above.
4. Flash the sketch:
   ```sh
   pio run -e uno -t upload        # or: -e nano
   ```
   Alternatively open `src/mw93c46.ino` in the Arduino IDE and upload it.
5. Install the Python dependency: `pip install pyserial`
6. Make a **backup** and show the current numbers:
   ```sh
   python3 atis.py dump
   ```
   Keep the dump in `dumps/` safe. It also contains the radio's calibration values.
7. **Write the new numbers.** A backup is made automatically first; afterwards the result is read back and verified:
   ```sh
   python3 atis.py set 9211234567                 # ATIS
   python3 atis.py mmsi 211234567 --dsc-enable    # MMSI (SOS/DSC version only)
   ```
8. Disconnect the Arduino 5 V and remove the clip, then connect 12 V.
9. Switch on via the handset and check with `E ↑ 88 E` / `E ↑ 87 E` (ATIS) and `E ↑ 98 E` / `E ↑ 97 E` (MMSI).

To go back to the previous state:
```sh
python3 atis.py restore dumps/nm93c46_<date>_dump.bin
```

## Tools

### `src/mw93c46.ino`: Arduino sketch
Microwire driver for the 93C46 in 64×16 mode. Controlled over the serial port (115200 baud, line ending `\n`, all values hex):

| Command | Function |
|---|---|
| `d` | dump the whole EEPROM |
| `r <adr>` | read one word |
| `w <adr> <word>` | write one word, then read it back and verify |

The sketch drives the bus only while a command runs; otherwise all pins are high-impedance. It never uses ERASE or ERAL, so it also works with replacement parts such as the AK93C45A, which do not support these commands. Write access is disabled again (EWDS) after every write.

### `atis.py`: Python tool
| Command | Function |
|---|---|
| `dump` | read three times, compare, save a backup, show ATIS and MMSI |
| `show` | show the stored ATIS, MMSI and DSC enable bit |
| `set <atis>` | make a backup, write the ATIS, verify |
| `mmsi <mmsi> [--dsc-enable]` | make a backup, write the MMSI (serial number untouched), optionally set the DSC enable bit, verify |
| `restore <file>` | write a backup back (only the words that differ) |

Optional: `--port /dev/ttyACM0`. Without it, the tool uses the first serial port it finds.

## Troubleshooting

- **The first read after connecting returns only `0000` in 0x00–0x0F:** The microcontroller accesses the EEPROM briefly after power-up. `atis.py` discards the first dump and then reads three times for comparison.
- **All words are `FFFF` or the dumps differ:** The clip is not seated properly, pin 1 is reversed, or pin 8 has no 5 V. Nothing is written in that case.
- **The Arduino disappears from USB:** A short while attaching the clip may trip the Uno's resettable fuse. Unplug USB for a minute and reattach the clip carefully.
- **The radio shows an unexpected channel set or ignores a change:** The clip was still attached during the test (see the warning above).
- **`error` for 82/83 or 92/93:** The number is locked. Write it directly with `atis.py`.
- **`error` for 97/98 although an MMSI is stored:** The DSC enable bit is not set (`atis.py mmsi … --dsc-enable`).

## Sources

- Manual RS8300/8400: [RigPix – Shipmate RS-8300](https://rigpix.com/marine/shipmate_rs8300.htm) (download the PDF from that page; RigPix blocks direct links from other sites)
- Schematics RS8300/8400 (peel.dk): <https://www.peel.dk/Shipmate/Equipment/Shipmate%20RS8300-8400%20-%20Marine%20VHF%20Radiotelephone%20(Schematics,%20bad%20quality%20scan).pdf>
- AK93C45A datasheet (replacement part): <https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/2521/AK93C45A_55A_64A_75A.pdf>

## License

[MIT](LICENSE)
