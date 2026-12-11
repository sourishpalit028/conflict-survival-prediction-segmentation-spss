# Survival Prediction and Risk Segmentation in a Simulated Russia–Ukraine Conflict Dataset Using IBM SPSS Modeler

## Overview
This project predicts individual survival outcomes (`life_status`: Alive vs. Dead) and segments conflict-affected populations into distinct risk profiles using **IBM SPSS Modeler 19.0**. It uses a custom-simulated Russia–Ukraine conflict dataset and combines supervised classification (**CHAID** Decision Tree and **Neural Network**) with unsupervised **TwoStep** clustering.

> **Important:** The dataset is simulated for academic and analytical practice. It is not a verified record of real people, casualties, or events in the Russia–Ukraine conflict. Model findings should not be used for real-world decisions.

## Problem Statement
Humanitarian and crisis-response operations need to understand how injury severity, access to medical care, shelter, food, water, family contact, and displacement may relate to survival outcomes. This project demonstrates how data mining methods can be used to study simulated records, identify patterns, compare classification models, and segment records by conflict exposure and displacement intensity.

The full problem statement is available in [`problem_statement.pdf`](problem_statement.pdf).

## Objectives
- Predict survival status (`life_status`: Alive / Dead) using CHAID and Neural Network classifiers.
- Compare model performance using the Analysis node in IBM SPSS Modeler.
- Identify important predictors and interpretable decision rules.
- Segment records into exposure profiles using TwoStep clustering.

## Dataset
- **File:** `war_dataset_RU.xlsx`
- **Worksheet:** `War Dataset`
- **Size:** 31,789 records and 23 attributes, as documented for this project.
- **Verified subset:** 28,080 records after filtering `data_known = 'yes'`.
- **Target:** `life_status` (Alive / Dead for verified records; Unknown excluded).

### Main attribute groups
- **Identifiers and verification:** `record_id`, `data_known`, `report_confidence`
- **Demographics and role:** `age`, `gender`, `person_type`, `region`
- **Medical and vulnerability factors:** `injury_severity`, `medical_access`, `shelter_access`, `food_access`, `water_access`, `family_contact`, `aid_received`, `property_damage`, `missing_person_report`
- **Exposure and displacement inputs for clustering:** `days_in_conflict_zone`, `incident_count`, `days_without_medical_care`, `days_displaced`, `evacuation_attempts`

## Tools and Technologies
- IBM SPSS Modeler 19.0
- CHAID Decision Tree
- Neural Network (MLP)
- TwoStep Clustering
- Microsoft Excel

## Methodology
1. Import `war_dataset_RU.xlsx` using the Excel source node and check field names and storage types.
2. Use a Filler node to replace blank values in `injury_severity`, `shelter_access`, and `property_damage` with `None`.
3. Use a Select node with `data_known = 'yes'` to retain records with known survival outcomes.
4. Use Type nodes to assign modeling roles:
   - For classification, set `life_status` as Target, exclude `record_id` and `data_known`, and use the other designated fields as inputs.
   - For clustering, use the five exposure and displacement variables listed above as inputs.
5. Train CHAID and Neural Network models and compare their performance using the Analysis node.
6. Use TwoStep clustering to group records by conflict exposure and displacement metrics.

## Results
The project documentation reports:
- `injury_severity` as the strongest CHAID predictor, followed by `person_type`, `medical_access`, `incident_count`, `water_access`, `age`, and `gender`.
- The Analysis node is used to compare the CHAID and Neural Network models.
- TwoStep clustering produced seven clusters (`cluster-1` through `cluster-7`) in the reported workflow.

These are results reported in the supplied project documentation; rerun the stream in IBM SPSS Modeler to reproduce and verify them.

## Conclusion
The project demonstrates a workflow combining interpretable classification, neural-network prediction, and clustering on a simulated conflict dataset. It provides an academic example of how data mining can explore survival-related patterns and exposure profiles.

## Project Files
| File | Description |
|---|---|
| `war_dataset_RU.xlsx` | Simulated dataset |
| `IBM_project.str` | IBM SPSS Modeler stream |
| `problem_statement.pdf` | Full problem statement |
| `README.md` | Project documentation |

## How to Use
1. Download or clone this repository.
2. Open `war_dataset_RU.xlsx` and review the `War Dataset` worksheet.
3. Open `IBM_project.str` in IBM SPSS Modeler 19.0.
4. If the stream asks for the Excel file location, reconnect the Excel source node to the downloaded `war_dataset_RU.xlsx` file.
5. Run the stream and inspect the CHAID, Neural Network, Analysis, and TwoStep outputs.

## Author
**Sourish Kumar Palit**  
Bachelor of Business Administration (BBA), NSHM Knowledge Campus, Kolkata
