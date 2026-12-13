# A 7.225 GHz one-bit reflectarray

This is my Antennovate 2026 project. I wanted to see whether a small, externally illuminated panel could redirect a reflected wave toward an area where the direct indoor path is blocked.

The finite model is a 64 × 64 mm board with 16 split-patch cells on a grounded RO4003C substrate. In FEKO, a lumped load across each patch gap represents the PIN diode's ON and OFF states. I compared row patterns on the same board under 30° TM illumination at 7.225 GHz.

![Isometric CADFEKO mesh view of the 4 × 4 board](images/board-isometric.png)

## What the simulation showed

- Across 7.125–7.325 GHz, the worst normal-incidence deviation from 180° ON/OFF phase separation was 15.7°. The minimum simulated reflection magnitude was −1.57 dB.
- The 8 × 8 array with an infinite ground model produced a lobe near +26° for row code `000111`. Its strongest response stayed at broadside.
- On the finite 4 × 4 board, the bare-board peak was at −32° and the alternating-row peak was at +48° in the signed angular cut. On the finer mesh, the +48° peak was 12.87 dB above the strongest response of the same coded board within ±10° of the bare-board direction.

The finite-board comparison covers one frequency and one incidence condition. The next step is to check a larger finite panel at several frequencies and incidence angles, then measure a prototype.

## Open the project

1. Download and extract the [original submission ZIP](https://github.com/Sanjayks683/antennovate-ris-feko/releases/tag/antennovate-submission), or clone this repository. Keep the `FEKO` directory beside the `.pfs` session.
2. In CADFEKO, open the [alternating-row board](submission/FEKO/01_Finite_Board_4x4/Finite_Board_4x4_Alternating_Rows_TM_30deg.cfx). The bare-board reference and comparison cases are in the same folder.
3. In POSTFEKO, open [Antennovate_RIS_Results.pfs](submission/Antennovate_RIS_Results.pfs) for the unit-cell curves and array comparisons. The `.out` files sit alongside their models.

The [presentation](submission/Antennovate_RIS_Presentation.pptx) walks through the setup and results. The [release](https://github.com/Sanjayks683/antennovate-ris-feko/releases/tag/antennovate-submission) also includes my 5:05 narrated demo.

K S Sanjay Sri Ramnath, Vellore Institute of Technology
