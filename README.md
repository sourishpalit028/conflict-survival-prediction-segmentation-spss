<div align="center">

# 🛡️ CONFLICT SURVIVAL PREDICTION & RISK SEGMENTATION
### **`CHAID` • `NEURAL NETWORK` • `TWOSTEP CLUSTERING` — `IBM SPSS MODELER 19.0`**

> *Predicting individual survival outcomes (`Alive` vs. `Dead`) and segmenting crisis-affected populations by conflict-exposure intensity using supervised and unsupervised data mining techniques on a simulated Russia–Ukraine conflict dataset.*

<br/>

[![IBM SPSS Modeler](https://img.shields.io/badge/IBM%20SPSS%20Modeler-19.0-052FAD?style=for-the-badge&logo=ibm&logoColor=white)](https://www.ibm.com/products/spss-modeler)
[![CHAID & Neural Net](https://img.shields.io/badge/Classification-CHAID%20%7C%20Neural%20Net-00796B?style=for-the-badge)](#1-part-1-survival-prediction-stream-chaid--neural-network)
[![TwoStep Clustering](https://img.shields.io/badge/Clustering-TwoStep%20(7%20Segments)-6A1B9A?style=for-the-badge)](#2-part-2-exposure-based-risk-segmentation-stream-twostep-clustering)
[![Dataset](https://img.shields.io/badge/Dataset-Simulated%20RU%20Conflict-C62828?style=for-the-badge)](#-dataset-architecture)

<br/>

[📌 Overview](#-overview) •
[🎯 Problem Statement](#-problem-statement) •
[🗺️ Pipeline Architecture](#️-end-to-end-pipeline-architecture) •
[🖥️ SPSS Streams](#️-ibm-spss-modeler-streams) •
[📈 Results](#-key-results--predictor-importance) •
[📁 Structure](#-project-structure) •
[👨‍💻 Author](#-author)

</div>

---

## 📊 Executive Snapshot

| Metric | Value | Operational Significance |
| :--- | :--- | :--- |
| **Total Simulated Records** | `31,789` | Custom-engineered Russia–Ukraine conflict dataset across **23 attributes** |
| **Verified Modeling Sample** | `28,080` (`88.3%`) | Filtered via `data_known = 'yes'` (`25,742` Alive \| `2,338` Dead) |
| **Classification Models** | `CHAID` + `Neural Net` | Benchmarked head-to-head via coincidence matrices in the **Analysis** node |
| **Top Mortality Driver** | `injury_severity` (`~65%`) | Primary chi-squared split separating low-risk cases from critical trauma |
| **Unsupervised Segments** | `7 Clusters` (`TwoStep`) | Distinct exposure profiles built from **5 continuous intensity metrics** |

---

## 📌 Overview
This repository presents a complete, end-to-end data mining solution developed in **IBM SPSS Modeler 19.0** (`IBM_project.str`) on a custom-simulated Russia–Ukraine conflict dataset (`war_dataset_RU.xlsx`). 

Rather than stopping at a single classifier, this workflow bridges **predictive modeling** and **unsupervised population segmentation**:
- **Supervised Classification (`CHAID` & `Neural Network`):** Predicts individual survival outcomes (`life_status`: `Alive` vs. `Dead`), uncovers interpretable decision rules, and compares classifier accuracy side-by-side.
- **Unsupervised Segmentation (`TwoStep Clustering`):** Groups verified conflict-affected individuals into **7 distinct exposure clusters** based on conflict duration, incident frequency, medical care delays, displacement length, and evacuation attempts.

---

## 🎯 Problem Statement

> 💡 **Executive Summary:** Manual triage during active armed conflicts delays life-saving interventions. By combining rule-based **CHAID** trees, **Neural Networks**, and **TwoStep** clustering on simulated Russia–Ukraine conflict records, relief planners can pinpoint critical mortality drivers and prioritize medical evacuations and aid delivery for high-exposure clusters.

<details>
<summary><b>📄 Click to expand the full Problem Statement</b></summary>
<br/>

In modern humanitarian and crisis response operations—such as those modeled on the Russia–Ukraine conflict—safeguarding human life and allocating scarce relief resources effectively remain among the most urgent operational challenges. Sustained shelling, critical infrastructure damage, and mass displacement across conflict-affected regions (including Kyiv, Kharkiv, Donetsk, Luhansk, Kherson, Zaporizhzhia, Odesa, Sumy, Chernihiv, and Crimea) expose civilians, military personnel, medical workers, and humanitarian responders to severe, life-threatening risks. Identifying which individuals face the highest risk of fatality—and understanding how different groups experience conflict exposure—directly determines emergency triage, medical evacuation speed, and survival outcomes. Relying solely on manual field assessments often delays intervention, making data-driven risk assessment both an operational and humanitarian necessity.

Despite capturing extensive field variables—including demographics, injury severity, medical access, shelter, food, water availability, family contact, and displacement histories—crisis response agencies often struggle to transform raw, incomplete records into timely, actionable insights. Traditional reporting methods frequently miss complex interactions across multiple vulnerability factors and unverified records, resulting in reactive crisis management rather than proactive aid deployment.

To explore and demonstrate data-driven crisis analytics safely, this project utilizes a custom-built, simulated Russia–Ukraine conflict dataset (`war_dataset_RU.xlsx`) created specifically for predictive modeling and segmentation. Using **IBM SPSS Modeler**, the study develops a Survival Prediction and Risk Segmentation workflow powered by the **CHAID** (Chi-squared Automatic Interaction Detector) Decision Tree algorithm, a **Neural Network** classifier, and **TwoStep** clustering. By analyzing verified simulated records, the classification models predict individual survival status (`life_status`: `Alive` vs. `Dead`), uncover primary mortality drivers, and compare predictive accuracy across algorithms, while TwoStep clustering groups individuals by conflict-exposure and displacement intensity (`days_in_conflict_zone`, `incident_count`, `days_without_medical_care`, `days_displaced`, and `evacuation_attempts`).

Ultimately, this solution demonstrates how humanitarian organizations and emergency planners can anticipate high-risk cases before critical deterioration occurs, prioritize medical evacuations, direct food, water, and shelter assistance to the most vulnerable clusters, and turn predictive analytics into a decisive, life-saving operational framework for complex crisis environments.

</details>

📎 *Download the formatted PDF version here:* **[`problem_statement.pdf`](problem_statement.pdf)**

---

## 🗺️ End-to-End Pipeline Architecture

```mermaid
flowchart LR
    A[("📁 Excel Source\nwar_dataset_RU.xlsx\n(31,789 Rows)")] --> B["🧹 Filler Node\nImpute @BLANK -> 'None'"]
    B --> C{"🔍 Select Node\ndata_known = 'yes'\n(28,080 Rows)"}
    
    C --> D1["⚙️ Type Node (Supervised)\nTarget: life_status\n20 Predictors"]
    D1 --> E1["🌳 CHAID Node\nDecision Tree"]
    D1 --> E2["🧠 Neural Net Node\nMLP Classifier"]
    E1 --> F1(["💎 CHAID Nugget"])
    E2 --> F2(["💎 Neural Net Nugget"])
    F1 --> F2
    F2 --> G1["📊 Analysis Node\nAccuracy & Coincidence"]
    F2 --> G2["📋 Table Node\nScored Predictions"]

    C --> D2["⚙️ Type Node (Unsupervised)\n5 Continuous Exposure Inputs"]
    D2 --> E3["🧩 TwoStep Node\nClustering Engine"]
    E3 --> F3(["💎 TwoStep Nugget\n7 Exposure Clusters"])

    style A fill:#0B192C,stroke:#1E88E5,color:#fff
    style C fill:#1E3E62,stroke:#4FC3F7,color:#fff
    style F1 fill:#F5B041,stroke:#9C640C,color:#000
    style F2 fill:#F5B041,stroke:#9C640C,color:#000
    style F3 fill:#F5B041,stroke:#9C640C,color:#000
    style G1 fill:#1B5E20,stroke:#66BB6A,color:#fff
```

---

## 📂 Dataset Architecture
- **Source File:** `war_dataset_RU.xlsx` (`War Dataset` worksheet)
- **Simulation Note:** Custom-built synthetic dataset designed specifically to replicate multi-variable crisis triage and displacement dynamics without exposing sensitive real-world casualty records.

| Domain | Variables | Preprocessing & SPSS Role |
| :--- | :--- | :--- |
| **Record Audit** | `record_id`, `data_known`, `report_confidence` | `record_id` & `data_known` excluded (`None`) post-filter; `report_confidence` kept as `Input` |
| **Demographics & Role** | `age`, `gender`, `person_type` (`Civilian`, `Military`, `Medical`, `Humanitarian`), `region` (10 Ukrainian oblasts) | Classification `Input` |
| **Critical Needs & Trauma** | `injury_severity`, `medical_access`, `shelter_access`, `food_access`, `water_access`, `family_contact`, `aid_received`, `property_damage`, `missing_person_report` | Blanks in `injury_severity`, `shelter_access`, & `property_damage` imputed as `"None"` via `Filler` |
| **Exposure Intensity** | `days_in_conflict_zone`, `incident_count`, `days_without_medical_care`, `days_displaced`, `evacuation_attempts` | Used in Classification **AND** isolated as the **5 `Input` fields** for TwoStep Clustering |
| **Outcome Target** | `life_status` (`Alive` vs. `Dead` for verified records; `3,709` `Unknown` excluded) | Classification **`Target`** (`Flag`) |

---

## 🖥️ IBM SPSS Modeler Streams

### 1️⃣ Part 1: Survival Prediction Stream (CHAID & Neural Network)
<div align="center">
  <img src="asset/1.png" alt="CHAID and Neural Network Classification Stream" width="95%"/>
</div>

* **ETL Chain:** `Excel` (`war_dataset_RU.xlsx`) $\rightarrow$ `Filler` (`@BLANK(@FIELD)` $\rightarrow$ `"None"`) $\rightarrow$ `Select` (`data_known = 'yes'`).
* **Dual-Model Benchmarking:** The `Type` node routes verified cases into both **CHAID** and **Neural Net** nodes. Their generated golden model nuggets are chained in sequence into a **Table** node (inspecting `$R-life_status` and `$N-life_status` predictions) and an **Analysis** node (evaluating coincidence matrices and overall accuracy).

---

### 2️⃣ Part 2: Exposure-Based Risk Segmentation Stream (TwoStep Clustering)
<div align="center">
  <img src="asset/2.png" alt="TwoStep Clustering Stream" width="95%"/>
</div>

* **Feature Isolation:** Branches from the verified dataset (`28,080` records) into a dedicated `Type` node where **only** the 5 continuous exposure variables (`days_in_conflict_zone`, `incident_count`, `days_without_medical_care`, `days_displaced`, `evacuation_attempts`) are set to `Input` and all other 18 fields are set to `None`.
* **Cluster Discovery:** The **TwoStep** node automatically identifies **7 distinct population segments** based on crisis exposure and displacement intensity.

---

## 🛠️ Step-by-Step Workflow Summary

<details>
<summary><b>⚙️ Click to view exact SPSS Modeler Node Configurations</b></summary>
<br/>

1. **Source Import (`Excel` Node):** Connected `war_dataset_RU.xlsx` (`War Dataset` worksheet) with *Read field names from file* enabled (`31,789` records).
2. **Blank Value Handling (`Filler` Node):** Selected `injury_severity`, `shelter_access`, and `property_damage`; set *Replace* to `Based on condition` (`@BLANK(@FIELD)`) and *Replace with* to `"None"`.
3. **Verification Filter (`Select` Node):** Applied *Include* condition `data_known = 'yes'` to remove `3,709` unverified `Unknown` records, leaving `28,080` clean records.
4. **Role Assignment (`Type` Nodes):**
   - *Classification Branch:* Set `life_status` as `Target`, `record_id` and `data_known` as `None`, and all remaining `20` variables as `Input`.
   - *Clustering Branch:* Set the `5` continuous exposure fields as `Input` and all other `18` fields as `None`.
5. **Model Execution & Evaluation:** Ran **CHAID** and **Neural Net**, linked both nuggets into **Analysis** (with *Coincidence matrices* enabled), and ran **TwoStep** clustering to inspect cluster quality and predictor importance.

</details>

---

## 📈 Key Results & Predictor Importance

### 🏆 CHAID Feature Importance Ranking
```text
injury_severity           █████████████████████████████████░  ~65.0%  (Dominant Mortality Driver)
person_type               █████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   ~9.0%  (Civilian vs. Frontline Role)
medical_access            ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   ~7.8%  (Care Availability Impact)
incident_count            ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   ~5.8%  (Direct Shelling/Incident Exposure)
water_access              ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   ~3.9%  (Essential Resource Scarcity)
age & gender              ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░   ~5.6%  (Demographic Vulnerability)
```

### 🔍 Core Analytical Findings
- **Compounding Risk Interaction:** CHAID decision rules demonstrate that mortality probability rises sharply when **Severe or Critical injuries** coincide with **Unavailable medical access** and higher incident frequency.
- **Model Consistency:** Chaining the **CHAID** and **Neural Network** nuggets into the **Analysis** node confirms strong predictive accuracy and high inter-model agreement across the `28,080` verified cases.
- **Actionable Crisis Segmentation:** **TwoStep** clustering partitions affected individuals into **7 distinct segments** (`cluster-1` through `cluster-7`), separating low-exposure residents from prolonged-displacement and high-incident cohorts that require immediate medical evacuation and shelter support.

---

## 📁 Project Structure
```text
conflict-survival-prediction-segmentation-spss/
│
├── asset/
│   ├── 1.png                        # CHAID & Neural Net classification stream screenshot
│   └── 2.png                        # TwoStep clustering stream screenshot
├── IBM_project.str                  # Complete IBM SPSS Modeler 19.0 stream file
├── README.md                        # Interactive project documentation
├── problem_statement.pdf            # Formatted project problem statement document
└── war_dataset_RU.xlsx              # Custom-simulated Russia–Ukraine conflict dataset
```

---

## 🔮 Future Enhancements
- **Ensemble Benchmarking:** Extend the classification stream with **Random Trees**, **C5.0**, and **XGBoost** nodes and compare ROC/AUC curves alongside overall accuracy.
- **Cluster-Outcome Cross-Profiling:** Merge the TwoStep cluster IDs (`$T-TwoStep`) back into the main stream to measure exact survival rates (`life_status`) and aid gaps (`aid_received`) per segment.
- **Interactive BI Dashboard:** Export scored predictions and cluster assignments into **Power BI** to visualize regional risk hotspots across all 10 Ukrainian regions.

---

## 👨‍💻 Author

<div align="center">

### **Sourish Kumar Palit**
*Bachelor of Business Administration (BBA) — NSHM Knowledge Campus, Kolkata*

[![GitHub Profile](https://img.shields.io/badge/GitHub-sourishpalit028-181717?style=for-the-badge&logo=github)](https://github.com/sourishpalit028)
[![IBM SPSS Modeler](https://img.shields.io/badge/Data%20Mining-IBM%20SPSS%20Modeler%2019.0-052FAD?style=for-the-badge&logo=ibm&logoColor=white)](https://github.com/sourishpalit028/conflict-survival-prediction-segmentation-spss)

*If you find this data mining workflow helpful, consider giving the repository a ⭐!*

</div>
