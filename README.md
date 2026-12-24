# TRPL Self-Calibration

This Python script converts a time-resolved photoluminescence (TRPL) decay into a curve of effective carrier lifetime versus excess hole concentration in crystalline silicon. 
It uses the self-calibration method of Parola et al. and retains the full injection dependence of the PL signal.

## Quick start

1. Download the repository and open a terminal in its root directory.
2. Install the dependencies with `python -m pip install -r requirements.txt`.
3. Place your measurement file in the same directory as `TRPL_Parola_auto.py`. Set `csv_file` at the top of the script to your filename. The default name is `100cc.csv`. Supply your own data.
4. Check the sample and excitation settings below. Run `python TRPL_Parola_auto.py`.
5. Inspect the plots. If they open in separate windows, close each window to continue. The script writes the CSV files after the last plot.

## How to cite

This code:
M. N. Mouhamadsiradjoudine, et al., "Coupling Spectroscopic Ellipsometry and Time-Resolved Photoluminescence to Monitor In Situ Growth and Semiconductor Functionality in Atomic Layer Deposition", (2027) manuscript in preparation

Original method:
S. Parola, et al., "Time-resolved photoluminescence for self-calibrated injection-dependent minority carrier lifetime measurements in silicon," Journal of Physics D: Applied Physics 48, no. 3 (2015): 035102. https://doi.org/10.1088/0022-3727/48/3/035102
