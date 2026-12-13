# Healthcare data preparation: quality and de-identification check

Training project on a 10-record sample described as synthetic. Not for clinical use.

| File | Contents |
|---|---|
| [healthcare_data_quality.ipynb](healthcare_data_quality.ipynb) | Classification, validation, cleaning, results |
| [healthcare_patients_sample.csv](healthcare_patients_sample.csv) | Input data |
| [patients_clean.csv](patients_clean.csv) | Clean dataset |
| [data_dictionary.csv](data_dictionary.csv) | Field definitions |
| [exception_log.csv](exception_log.csv) | Open issues and next steps |

## Checklist
1. **Classification and de-identification:** notebook section 1.
2. **Ranges, types, missing values, duplicate IDs:** section 2.
3. **Cleaning without invented values:** section 3.

## Findings
- No missing values, duplicate IDs or rule failures.
- Two doses need source confirmation (PAT-204, PAT-210).
- Dose frequency and route, lab units and the readmission window are not recorded.
- Age and gender make every row unique, so real data would need stronger protection.

## Run it
`pip install pandas jupyter`, then open the notebook and choose Run All.
