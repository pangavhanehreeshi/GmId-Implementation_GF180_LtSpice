\# GF180MCU — gm/ID Technology Characterization



!\[Technology](https://img.shields.io/badge/Technology-GF180MCU-blue)

!\[Simulator](https://img.shields.io/badge/Simulator-LTspice-red)

!\[Python](https://img.shields.io/badge/Python-NumPy%20%7C%20SciPy%20%7C%20Matplotlib-blue)

!\[MATLAB](https://img.shields.io/badge/Lookup%20Table-MATLAB-orange)

!\[Status](https://img.shields.io/badge/Status-NMOS%20DC%20Characterization-green)



\## Overview



This project demonstrates a beginner-friendly technology characterization workflow for \*\*gm/ID-based analog IC design using the GF180MCU open-source PDK\*\*.



The objective is to bridge the gap between transistor-level SPICE simulations and lookup-table-based analog circuit sizing. Instead of repeatedly simulating individual transistors to determine their operating points, a multidimensional technology sweep is performed to characterize the device over a range of geometries and bias conditions.



The simulation data is processed using Python to generate a MATLAB-compatible lookup table and transistor characterization plots that can be used to explore current efficiency, intrinsic gain, current density, channel length selection and body-bias effects.



The current implementation focuses on the \*\*3.3 V NMOS device at the typical (TT) process corner\*\*. It is intended as an educational foundation for further development of gm/ID-based design automation.



\## Workflow



```mermaid

flowchart TD

&#x20;   A\[GF180MCU SPICE Models] --> B\[LTspice NMOS Testbench]

&#x20;   B --> C\[Multidimensional DC Technology Sweep]

&#x20;   C --> D\[ASCII RAW Simulation Data]

&#x20;   D --> E\[Python Parsing and Validation]

&#x20;   E --> F\[Numerical GM and GDS Extraction]

&#x20;   F --> G\[MATLAB-Compatible MAT Lookup Table]

&#x20;   G --> H\[Python Characterization Plots]

&#x20;   G --> I\[Analog IC Sizing and Lookup Queries]

```



\## 1. Technology Sweep



A four-terminal NMOS testbench is implemented in LTspice using the GF180-compatible `nmos\_3p3` transistor model. Independent voltage sources control the gate, drain and bulk voltages, while the source is grounded.



<!-- Insert the final LTspice schematic here, e.g. !\[NMOS technology sweep testbench](docs/figures/nmos\_techsweep.png) -->



\### Sweep configuration



| Parameter | Value |

|---|---|

| Technology | GF180MCU |

| Device | `nmos\_3p3` |

| Process corner | TT |

| Channel width | 5 µm |

| Channel lengths | 0.28, 0.38, 0.39, 0.40, 0.41, 0.42, 0.43, 0.44, 0.45, 0.50, 0.60, 0.70, 1, 2, 3 µm |

| Gate-source voltage | 0–3.3 V |

| Drain-source voltage | 0–3.3 V |

| Voltage step | 25 mV |

| Source-bulk voltage | 0, 0.2, 0.4, 0.6 V |

| Temperature metadata | 300 K nominal; verify simulator temperature |



The sweep comprises 15 channel lengths, 4 body-bias values and 133 points along each of the gate and drain voltage axes:



\*\*15 × 4 × 133 × 133 = 1,061,340 operating points.\*\*



The LTspice directives are:



```spice

.inc ..\\gf180\_spice\_models\\cmos\_tt.txt



.param Lx=0.28u

.param Vsbx=0



.step param Lx list 0.28u 0.38u 0.39u 0.40u 0.41u 0.42u 0.43u 0.44u 0.45u 0.5u 0.6u 0.7u 1u 2u 3u

.step param Vsbx list 0 0.2 0.4 0.6



.dc VGS 0 3.3 25m VDS 0 3.3 25m

.save V(g) V(d) V(b) V(meta\_l) Id(M1)

```



The transistor geometry is parameterized using `L={Lx}` and `W=5u`. The body-bias source is connected with its positive terminal grounded, so that `VSB = -V(b)`.



An isolated behavioural voltage source, `V={Lx\*1e6}`, records the swept channel length in micrometres at the `meta\_l` node. It does not electrically load the device under test. The recorded length can be used to validate the stepped simulation order during parsing.



The voltage sweep is a characterization grid, not a declaration that all terminal-voltage combinations are safe for circuit operation. Check the applicable PDK device voltage and junction-bias limits before using the data for a design.



\## 2. Simulation Data Processing



LTspice is executed in batch mode to generate a text-readable ASCII `.raw` file. No manual waveform plotting or text conversion is required.



The Python parser reads the simulation header and numerical values, checks the expected point count, identifies the sweep order and reconstructs the multidimensional drain-current array.



The internal Python array convention is:



```text

ID\[L, VSB, VDS, VGS]

Shape: (15, 4, 133, 133)

```



The transconductance and output conductance are calculated numerically from the DC current data:



$$

g\_m = \\left.\\frac{\\partial I\_D}{\\partial V\_{GS}}\\right|\_{V\_{DS},V\_{SB},L}

$$



$$

g\_{ds} = \\left.\\frac{\\partial I\_D}{\\partial V\_{DS}}\\right|\_{V\_{GS},V\_{SB},L}

$$



The developed flow uses a local polynomial derivative (Savitzky–Golay filter, seven-point window, third-order polynomial) to estimate these quantities along the corresponding voltage axes.



The principal sizing metrics are then calculated from the extracted data:



| Metric | Expression | Design application |

|---|---|---|

| Current efficiency | $g\_m/I\_D$ | Inversion level and current selection |

| Current density | $I\_D/W$ | Transistor width selection |

| Intrinsic gain | $g\_m/g\_{ds}$ | Channel length selection |

| Output resistance | $1/g\_{ds}$ | Small-signal output resistance |



Numerical differentiation and low-current division can introduce errors, particularly near the edges of the sweep and in weak inversion. The plotting code filters unsuitable points; these filters are not a substitute for validating the extracted derivatives against independent small-signal simulations.



\## 3. MATLAB-Compatible Lookup Table



The processed data is exported with `scipy.io.savemat()` into `matlab/gf180\_nmos\_tt.mat`. MATLAB is not required to generate the file.



The lookup table uses the following dimension order:



```text

\[L, VGS, VDS, VSB]

Shape: (15, 133, 133, 4)

```



The MATLAB structure is named `nch`.



| Field | Description | Unit |

|---|---|---|

| `INFO` | Technology information | — |

| `CORNER` | Process corner | — |

| `TEMP` | Nominal temperature metadata | K |

| `L` | Channel length vector | µm |

| `W` | Characterization width | µm |

| `NFING` | Finger-count metadata | — |

| `VGS` | Gate-source voltage vector | V |

| `VDS` | Drain-source voltage vector | V |

| `VSB` | Source-bulk voltage vector | V |

| `ID` | Drain current | A |

| `GM` | Numerical transconductance | S |

| `GDS` | Numerical output conductance | S |



To inspect the database in MATLAB from the repository root:



```matlab

load('matlab/gf180\_nmos\_tt.mat');

nch

size(nch.ID)

size(nch.GM)

size(nch.GDS)

```



Expected size for each device-parameter array:



```text

15   133   133   4

```



\## 4. Characterization Results



The plotting notebook loads the generated MAT file and produces SVG characterization plots. Representative channel lengths are used for readability, while the full length grid remains available in the lookup table.



\### Current efficiency versus gate voltage



!\[gm/ID versus VGS](gf180\_nmos\_plots/gm\_ID-VGS\_nmos.svg)



This plot illustrates the relationship between gate bias and transconductance efficiency.



\### Current density versus current efficiency



!\[ID/W versus gm/ID](gf180\_nmos\_plots/ID\_W-gm\_ID\_nmos.svg)



The fundamental width-selection chart for gm/ID sizing. Once the current and inversion level are chosen, the required width can be estimated from the current density.



\### Intrinsic gain versus current efficiency



!\[gm/gds versus gm/ID](gf180\_nmos\_plots/gm\_gds-gm\_ID\_nmos.svg)



This plot helps compare the available intrinsic gain at different channel lengths and inversion levels.



\### Intrinsic gain versus channel length



!\[Intrinsic gain versus length](gf180\_nmos\_plots/gm\_gds-L-fixed\_gm\_ID\_nmos.svg)



Comparing channel lengths at a fixed gm/ID provides a useful starting point for selecting device geometry based on gain requirements.



\### Body-bias dependence



!\[Body bias effect](gf180\_nmos\_plots/gm\_ID-VGS-body\_bias\_nmos.svg)



The body-bias sweep allows investigation of how source-bulk voltage changes the gate bias required for a given current efficiency.



Additional characterization plots are available in the \[plots directory](gf180\_nmos\_plots/), including current density versus gate voltage, gain versus length at fixed gate bias, and current density versus length at fixed gm/ID.



\## 5. Using the Database for gm/ID Sizing



A basic sizing sequence is:



1\. Determine the required transconductance from the circuit specifications.

2\. Select a suitable gm/ID operating point.

3\. Calculate the required drain current.

4\. Select a channel length using the intrinsic-gain curves.

5\. Obtain the current density at the selected length, gm/ID, drain voltage and body bias.

6\. Calculate the transistor width and verify the resulting device in SPICE.



$$

I\_D = \\frac{g\_m}{g\_m/I\_D}

$$



$$

W = \\frac{I\_D}{I\_D/W}

$$



For example, if a circuit requires 100 µS of transconductance and a gm/ID of 10 V⁻¹ is selected, the required drain current is 10 µA. If the lookup table returns a current density of 2 µA/µm at the chosen geometry and bias, the estimated width is 5 µm.



These numbers are illustrative, not measured GF180 lookup results. Width scaling is an approximation based on the 5 µm characterization device and must be checked for geometry-dependent effects.



\## 6. Repository Structure



```text

techsweep\_gmid/

├── docs/                    # Technical report and documentation

├── gf180\_nmos\_plots/         # Generated SVG characterization plots

├── gf180\_spice\_models/       # LTspice-compatible GF180 model files

├── ltspice/

│   └── gf180\_nmos\_test.asc   # NMOS technology sweep testbench

├── matlab/

│   └── gf180\_nmos\_tt.mat     # Final lookup table

├── python/

│   ├── test\_parser.ipynb     # RAW parsing and MAT generation

│   └── Plots.ipynb           # Characterization plots

├── .gitignore

├── LICENSE

└── README.md

```



Generated `.raw`, `.log` and intermediate `.npz` files are not required in the repository. They can be regenerated locally. The notebook names above assume the parser has been renamed to `test\_parser.ipynb`.



\## 7. Getting Started



\### Prerequisites



\- LTspice (Windows command examples below)

\- LTspice-compatible GF180MCU SPICE models

\- Python 3.10 or later

\- NumPy, SciPy, Matplotlib and Jupyter Notebook

\- MATLAB (optional, for MATLAB-based lookup and analysis)



Install the Python dependencies:



```bash

python -m pip install numpy scipy matplotlib notebook

```



\### Step 1 — Obtain the model files



Ensure that the compatible TT model is available at `gf180\_spice\_models/cmos\_tt.txt` and that the schematic's `.inc` directive resolves to it. If the model files are not distributed with the repository, obtain the compatible model package from its original source and follow its licensing terms.



\### Step 2 — Run the LTspice technology sweep



From the repository root, open PowerShell and execute:



```powershell

cd .\\ltspice

\& "C:\\Program Files\\ADI\\LTspice\\LTspice.exe" -b -ascii -Run ".\\gf180\_nmos\_test.asc"

```



Adjust the executable path if LTspice is installed elsewhere. Allow the simulator to finish before proceeding.



The expected output is `ltspice/gf180\_nmos\_test.raw`. Verify that the header contains `Values:` rather than `Binary:` and that `No. Points` is 1061340 for the complete sweep.



\### Step 3 — Generate the lookup table



Open `python/test\_parser.ipynb` in Jupyter Notebook and run all cells. The notebook should read the RAW file from `ltspice/` and save `gf180\_nmos\_tt.mat` in `matlab/`.



Verify the reconstructed shape `(15, 4, 133, 133)` before the final axis permutation. Check the body-bias values, stepped channel lengths and voltage grids against the schematic and simulation log.



\### Step 4 — Generate the plots



Open `python/Plots.ipynb` and run all cells. The notebook reads the MAT file from `matlab/` and writes the figures into `gf180\_nmos\_plots/`.



Alternatively, the supplied MAT file can be used directly for plotting without rerunning LTspice.



\## 8. Current Scope and Limitations



This project is an educational characterization workflow, not an official foundry-qualified characterization database.



\- The current dataset covers NMOS DC characterization at the TT corner.

\- GM and GDS are numerical estimates, rather than directly exported compact-model operating-point parameters.

\- The current-density threshold and gm/ID range used by the plotting notebook may exclude parts of weak or strong inversion. Non-monotonic branches require care during inverse lookup.

\- Capacitance, transition frequency, threshold voltage and body transconductance are not yet included in the exported lookup table.

\- Temperature, process-corner accuracy, derivative convergence and width scaling require additional validation before design sign-off.



\## 9. Future Development



\- \[x] GF180 NMOS technology sweep in LTspice

\- \[x] ASCII RAW data generation

\- \[x] Python data reconstruction and numerical parameter extraction

\- \[x] MATLAB-compatible lookup-table generation

\- \[x] DC gm/ID characterization plots

\- \[ ] PMOS characterization

\- \[ ] Independent small-signal validation of GM and GDS

\- \[ ] Body transconductance (GMB) extraction

\- \[ ] Capacitance and transition-frequency characterization

\- \[ ] Process-corner and temperature sweeps

\- \[ ] Automated inverse lookup and transistor sizing functions

\- \[ ] Analog circuit design example using the generated database



\## References and Acknowledgements



\- \[GF180MCU Open PDK](https://github.com/google/gf180mcu-pdk) — open-source process design kit.

\- \[GF180MCU documentation](https://gf180mcu-pdk.readthedocs.io/) — technology and device information.

\- \[LTspice — Analog Devices](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) — SPICE simulation environment.

\- Boris Murmann and Paul G. A. Jespers, \*Systematic Design of Analog CMOS Circuits: Using Pre-Computed Lookup Tables\*, Cambridge University Press, 2017.

\- \[gm/ID design resources by Boris Murmann](https://github.com/bmurmann/Book-on-gm-ID-design).

\- \[IHP Open PDK](https://github.com/IHP-GmbH/IHP-Open-PDK) — reference for the technology-sweep methodology that motivated this implementation.



The GF180MCU PDK and any LTspice-compatible model adaptations belong to their respective contributors. Retain the original notices and cite the specific model package and tutorial used when publishing this repository.



\## License



See \[LICENSE](LICENSE) for the licensing terms of the project. Third-party PDK models and software retain their respective licenses. LTspice is a separately distributed simulator, not an open-source component of this project.



\---



\*Developed as a learning-oriented foundation for systematic analog and mixed-signal IC design using an open-source process design kit.\*



