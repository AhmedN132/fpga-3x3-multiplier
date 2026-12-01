# 3 x 3-bit unsigned multiplier

Nine AND partial products and six full-adder stages.

## Platform
- Quartus Prime Lite 18.1
- DE10-Lite / MAX 10 `10M50DAF484C7G`
- Original schematic-based design (BDF)

## Schematic
![Quartus schematic](schematic.png)

## Build and run
1. Install Quartus Prime Lite with MAX 10 device support.
2. Open `multiplier.qpf` and confirm `multiplier` is the top-level entity.
3. Run Processing > Start Compilation.
4. Use Quartus Programmer and USB-Blaster to load the generated SOF on the DE10-Lite.
5. Apply the inputs and compare with the reference cases.

Original compilation evidence: [build summary](build-summary.txt). No new Quartus compilation was performed during packaging.

## Project files
- `fa1bit.bdf`
- `fa1bit.bsf`
- `multiplier.bdf`
- `multiplier.qpf`
- `multiplier.qsf`

## FPGA pin assignments
| Signal | Pin |
|---|---|
| `e0` | `PIN_C12` |
| `e1` | `PIN_A12` |
| `e2` | `PIN_B12` |
| `f0` | `PIN_C10` |
| `f1` | `PIN_C11` |
| `f2` | `PIN_D12` |
| `y0` | `PIN_A8` |
| `y1` | `PIN_A9` |
| `y2` | `PIN_A10` |
| `y3` | `PIN_B10` |
| `y4` | `PIN_D13` |
| `y5` | `PIN_C13` |

## Verification
Lab 2, Table 5. Values transcribed from the report; its narrative is inconsistent about whether hardware measurements were finalized.

The author confirms the designs were tested on paper and worked. Original handwritten records were not supplied; newly calculated vectors are reference cases, not independently observed measurements.

- [Test cases (PDF)](test-cases.pdf)
- [Test cases (CSV)](test-cases.csv)

## Credits
University of Calgary ENEL 353 coursework. Ahmed Nasr and Faisal Al-Taie (joint lab work).

Publish only with course and collaborator permission. Original vendor notices are retained.
