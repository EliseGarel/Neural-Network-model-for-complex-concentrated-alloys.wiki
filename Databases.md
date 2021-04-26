## Databases content:
The databases are associating a composition measured by EDX with hardness and elastic modulus measurements. For Each composition, 5 nanoindentation test were carried out.


| Zr (%at) |  Nb (%at) | Ti (%at) | Mo (%at) | Cr (%at) | Zr (%m) |  Nb (%m) | Ti (%m) | Mo (%m) | Cr (%m)   | E (GPa) | H (GPa) |                
|----------|-----------|----------|----------|---------|---------|---------|-----------|----------|----------|---------|---------|
|          |           |          |          |         |         |         |           |          |          |         |          |
|          |           |          |          |         |         |         |           |          |          |         |          |
|          |           |          |          |         |         |         |           |          |          |         |          |


## The databases:
  - Raw_data                          : acquired data without any treatment
  - Raw_data_corrected                : acquired data with hardness H an elastic modulus E correction with respect to calibration measurment on fused silica
  - Raw_data_threshold_with_outliers  : corrected data with a H and E threshold (no negative or zero values)
  - Raw_data_without_outliers         : Q_test to find extremum outliers with a 0.05 confidence index, lead after a Shapiro normality test. There are only 5 values of H and E for each composition value, thus the normality test is not lead in perfect condition, though Shapiro is adapted to small 
                                      samples.
  - Raw_data_without_outliers_averages: the Raw_data_without_outliers are grouped per composition, the hardness and modulus valus are averaged and the standard deviations stdH and stdE are computed and added to the database as 2 supplementary outputs

NB: Databases will be soon available, after future publications 