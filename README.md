# Delaware River Tidal Coherence and Phase Analysis

This MATLAB project compares hourly water levels at Lewes, Delaware,
and Philadelphia. It uses Welch spectra and the cross-spectrum to estimate
how closely the two records are related at different tidal frequencies.

The script uses 200 simulation trials to estimate the coherence level
expected by chance. It then calculates phase differences at six tidal
frequencies and uses them to estimate the tidal delay between stations.

## How to run

Place both CSV files in the same folder as `delaware_river_tidal_analysis.m`.
Set that folder as the MATLAB current folder and run the script. Both
records must contain all expected hourly timestamps and valid water levels.
