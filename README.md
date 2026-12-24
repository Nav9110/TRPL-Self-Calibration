# TRPL Self-Calibration

This Python script converts a time-resolved photoluminescence (TRPL) decay into a curve of effective carrier lifetime versus excess hole concentration in crystalline silicon. 
It uses the self-calibration method of Parola et al. and retains the full injection dependence of the PL signal.

## Quick start

1. Download the repository and open a terminal in its root directory.
2. Install the dependencies with `python -m pip install -r requirements.txt`.
3. Place your measurement file in the same directory as `TRPL_Parola_auto.py`. Set `csv_file` at the top of the script to your filename. The default name is `100cc.csv`. Supply your own data.
4. Check the sample and excitation settings below. Run `python TRPL_Parola_auto.py`.
5. Inspect the plots. If they open in separate windows, close each window to continue. The script writes the CSV files after the last plot.

