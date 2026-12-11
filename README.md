# Survival Prediction and Risk Segmentation in a Simulated Russia–Ukraine Conflict Dataset Using IBM SPSS Modeler

## Overview
This project predicts individual survival outcomes (`life_status`: Alive vs. Dead) and segments conflict-affected populations into distinct risk profiles using **IBM SPSS Modeler 19.0**. Built on a custom-simulated Russia–Ukraine war dataset (`war_dataset_RU.xlsx`), the workflow combines supervised classification (**CHAID** Decision Tree and **Neural Network** models) with unsupervised **TwoStep** clustering to identify key mortality drivers, compare predictive accuracy, and categorize individuals based on conflict exposure and displacement intensity.

## Problem Statement
In modern humanitarian and crisis response operations—such as those modeled on the Russia–Ukraine conflict—safeguarding human life and allocating scarce relief resources effectively remain among the most urgent operational challenges. Sustained shelling, critical infrastructure damage, and mass displacement across conflict-affected regions (such as Kyiv, Kharkiv, Donetsk, Luhansk, Kherson, Zaporizhzhia, Odesa, Sumy, Chernihiv, and Crimea) expose civilians, military personnel, medical workers, and humanitarian responders to severe, life-threatening risks. Identifying which individuals face the highest risk of fatality—and understanding how different groups experience conflict exposure—directly determines emergency triage, medical evacuation speed, and survival outcomes. Relying solely on manual field assessments often delays intervention, making data-driven risk assessment both an operational and humanitarian necessity.

Despite capturing extensive field variables—including demographics, injury severity, medical access, shelter, food, water availability, family contact, and displacement histories—crisis response agencies often struggle to transform raw, incomplete records into timely, actionable insights. Traditional reporting methods frequently miss complex interactions across multiple vulnerability factors and unverified records, resulting in reactive crisis management rather than proactive aid deployment.

To explore and demonstrate data-driven crisis analytics safely, this project utilizes a custom-built, simulated Russia–Ukraine conflict dataset (`war_dataset_RU.xlsx`) created specifically for predictive modeling and segmentation. Using **IBM SPSS Modeler**, the study develops a Survival Prediction and Risk Segmentation workflow powered by the **CHAID** (Chi-squared Automatic Interaction Detector) Decision Tree algorithm, a **Neural Network** classifier, and **TwoStep** clustering. By analyzing verified simulated records, the classification models predict individual survival status (`life_status`: Alive vs. Dead), uncover primary mortality drivers, and compare predictive accuracy across algorithms, while TwoStep clustering groups individuals by conflict-exposure and displacement intensity (`days_in_conflict_zone`, `incident_count`, `days_without_medical_care`, `days_displaced`, and `evacuation_attempts`).

Ultimately, this solution demonstrates how humanitarian organizations and emergency planners can anticipate high-risk cases before critical deterioration occurs, prioritize medical evacuations, direct food, water, and shelter assistance to the most vulnerable clusters, and turn predictive analytics into a decisive, life-saving operational framework for complex crisis environments.

## Objective
To build and evaluate an end-to-end data mining stream in IBM SPSS Modeler that:
- Predicts individual survival status (`life_status`: Alive vs. Dead) using **CHAID** and **Neural Network** classifiers.
- Compares model performance and coincidence matrices via the **Analysis** node to select the higher-accuracy classifier.
- Identifies key predictors and interpretable decision rules driving survival outcomes.
- Segments verified records into distinct crisis-exposure profiles using **TwoStep** clustering.

## Dataset
**Source:** Custom-simulated dataset (`war_dataset_RU.xlsx`, Worksheet: `War Dataset`) created specifically for predictive modeling and segmentation (31,789 total records across 23 attributes; 28,080 verified records after filtering `data_known = 'yes'`).

**Key Attributes:**
- **Identifiers & Verification:** `record_id` (excluded from modeling), `data_known` (`yes` / `no`), `report_confidence` (`High`, `Medium`, `Unverified`)
- **Demographics & Role:** `age`, `gender`, `person_type` (`Civilian`, `Military`, `Medical worker`, `Humanitarian worker`), `region` (10 Ukrainian regions)
- **Medical & Vulnerability Factors:** `injury_severity` (`None`, `Minor`, `Moderate`, `Severe`, `Critical`), `medical_access`, `shelter_access`, `food_access`, `water_access`, `family_contact`, `aid_received`, `property_damage`, `missing_person_report`
- **Conflict Exposure & Displacement Metrics (Clustering Inputs):** `days_in_conflict_zone`, `incident_count`, `days_without_medical_care`, `days_displaced`, `evacuation_attempts`
- **Target Variable:** `life_status` (`Alive` / `Dead` for verified records; `Unknown` excluded)

## Tools and Technologies
- **IBM SPSS Modeler 19.0** – End-to-end visual stream design, data preparation, modeling, and evaluation
- **CHAID Algorithm** – Chi-squared Automatic Interaction Detector for rule-based survival classification
- **Neural Network (MLP)** – Multi-layer perceptron classifier for nonlinear pattern recognition
- **TwoStep Clustering** – Unsupervised segmentation on continuous exposure and displacement metrics
- **Microsoft Excel** – Dataset creation and initial tabular storage (`war_dataset_RU.xlsx`)

## Methodology
1. **Data Import (`Excel` Source Node):** Loaded `war_dataset_RU.xlsx` (`War Dataset` worksheet, 31,789 records) into IBM SPSS Modeler and verified field names and storage types.
2. **Data Cleaning (`Filler` Node):** Replaced blank/null entries (`@BLANK(@FIELD)`) in `injury_severity`, `shelter_access`, and `property_damage` with `"None"` to preserve valid non-incident categories.
3. **Record Filtering (`Select` Node):** Applied the condition `data_known = 'yes'` to retain 28,080 verified records with known survival outcomes (`Alive` or `Dead`) and exclude 3,709 `Unknown` records.
4. **Variable Role Assignment (`Type` Node):**
   - *Classification Branch:* Set `life_status` as **Target**, excluded `record_id` and `data_known` (`None`), and assigned the remaining 20 attributes as **Input**.
   - *Clustering Branch:* Assigned **Input** exclusively to the 5 continuous exposure variables (`days_in_conflict_zone`, `incident_count`, `days_without_medical_care`, `days_displaced`, `evacuation_attempts`) and set all other fields to **None**.
5. **Supervised Modeling & Comparison (`CHAID`, `Neural Net`, & `Analysis` Nodes):** Trained both CHAID and Neural Network models on `life_status`, chained the resulting model nuggets sequentially, and evaluated coincidence matrices and accuracy percentages in the **Analysis** node.
6. **Unsupervised Segmentation (`TwoStep` Node):** Executed TwoStep clustering to group affected individuals based on conflict-exposure intensity and inspected cluster distributions and predictor importance.

## Results
- **Primary Mortality Predictors (CHAID):** `injury_severity` emerged as the dominant predictor (~0.65 relative importance), followed by `person_type` (~0.09), `medical_access` (~0.08), `incident_count` (~0.06), `water_access` (~0.04), `age` (~0.03), and `gender` (~0.03).
- **Model Comparison:** Chaining the **CHAID** and **Neural Network** model nuggets into the **Analysis** node enabled direct side-by-side accuracy benchmarking and agreement verification across all 28,080 verified records.
- **Population Segmentation (TwoStep):** Partitioned the verified population into **7 distinct clusters** (`cluster-1` through `cluster-7`) characterized by varying combinations of conflict duration, incident frequency, medical care delays, displacement duration, and evacuation attempts.

## Conclusion
Combining **CHAID**, **Neural Network**, and **TwoStep** clustering in IBM SPSS Modeler provides both interpretable decision rules and automated risk segmentation for crisis-response datasets. Identifying high-risk combinations—such as severe injuries paired with unavailable medical care—alongside high-exposure displacement clusters demonstrates how predictive analytics can guide faster triage and targeted humanitarian aid allocation.

![IBM SPSS Modeler Stream Preview](asset/stream_preview.png)

### IBM SPSS Modeler Stream Preview

The screenshot above illustrates the complete workflow built in IBM SPSS Modeler 19.0 (`IBM project.str`) to predict survival outcomes and segment conflict-affected individuals.

The stream includes:
- **Data Ingestion & Preparation:** `Excel` source node (`war_dataset_RU.xlsx`), `Filler` node replacing blanks with `"None"`, and `Select` node filtering `data_known = 'yes'`.
- **Classification Pipeline:** `Type` node feeding into **CHAID** and **Neural Net** modeling nodes, chained model nuggets, a `Table` output of scored predictions, and an `Analysis` node comparing model accuracy.
- **Clustering Pipeline:** A dedicated `Type` node passing the 5 continuous exposure variables into the **TwoStep** clustering node to generate the 7-cluster segmentation model.

## Future Work
- Incorporate additional ensemble classifiers (such as Random Trees or XGBoost) and compare ROC/AUC metrics alongside overall accuracy.
- Profile demographic and survival rates (`life_status`) across each of the 7 TwoStep clusters to design cluster-specific aid protocols.
- Build an interactive KPI dashboard (Power BI / Excel) to visualize regional risk hotspots and cluster distributions.

## Project Structure
```text
conflict-survival-prediction-segmentation-spss/
│
├── asset/
│   └── stream_preview.png           # IBM SPSS Modeler stream screenshot
├── problem_statement.pdf            # Detailed project problem statement
├── war_dataset_RU.xlsx              # Simulated Russia-Ukraine conflict dataset
├── IBM project.str                  # IBM SPSS Modeler 19.0 stream (CHAID, Neural Net, TwoStep)
└── README.md                        # Project documentation
```

## Author
**Sourish Kumar Palit**  
*Bachelor of Business Administration (BBA), NSHM Knowledge Campus, Kolkata*
