# Bengaluru Parking Intelligence System — ParkIntel
**Flipkart GridLock 2.0 — Round 2 Submission**

ParkIntel is an AI-powered spatial analytics and predictive deployment system designed for the Bengaluru Traffic Police (ASTraM). By analyzing over 298,000+ real parking violation records, the system transforms raw spatial-temporal infraction data into actionable enforcement intelligence, allowing authorities to transition from reactive policing to proactive, data-driven traffic management.

---

## System Design & Architecture

ParkIntel operates as a decoupled, two-stage system: an offline **Data Processing & Analytics Pipeline** and an interactive, real-time **Enforcement Dashboard**.

### 1. End-to-End System Architecture
The diagram below illustrates the flow of data from the raw CSV input, through the processing pipeline steps, into serialized storage, and finally to the dashboard interface and external map integrations.

```mermaid
graph TD
    subgraph Input Data ["Input Data Source"]
        A[Raw ASTraM Dataset CSV<br>298,277+ Records]
    end

    subgraph Data Pipeline ["Data Pipeline Engine (run_pipeline.py)"]
        B["01_clean_and_score.py<br>(Data cleaning & spatial filtering)"]
        C["02_cluster_hotspots.py<br>(DBSCAN Spatial Clustering)"]
        D["03_pii_scoring.py<br>(Parking Impact Index Computation)"]
        E["04_temporal_analysis.py<br>(Peak Hour & Day Analysis)"]
        F["05_repeat_offenders.py<br>(Vehicle Repeat Profiling)"]
        
        A --> B
        B -- "processed_data.pkl" --> C
        C -- "hotspot_zones.pkl &<br>processed_data_clustered.pkl" --> D
        D -- "ranked_zones.pkl" --> E
        D -- "ranked_zones.pkl" --> F
        C -- "processed_data_clustered.pkl" --> E
        C -- "processed_data_clustered.pkl" --> F
    end

    subgraph Intermediate Storage ["Intermediate Data Store (data/processed/)"]
        G[(processed_data.pkl)]
        H[(hotspot_zones.pkl)]
        I[(processed_data_clustered.pkl)]
        J[(ranked_zones.pkl)]
        K[(temporal_data.pkl)]
        L[(repeat_offenders.pkl)]

        B --> G
        C --> H
        C --> I
        D --> J
        E --> K
        F --> L
    end

    subgraph Frontend Application ["Frontend Application (dashboard/)"]
        M[app.py<br>Streamlit Dashboard]
        N[patrol_allocation.py<br>Patrol Allocation Engine]
        
        M <--> N
        
        G -.-> M
        H -.-> M
        I -.-> M
        J -.-> M
        K -.-> M
        L -.-> M
    end

    subgraph External Map APIs ["External Map APIs"]
        O[MapMyIndia / Mappls API]
        P[Folium Maps]
        M <--> O
        M <--> P
    end
```

### 2. Algorithmic Data Flow
The logical progression of calculations, spatial clustering, and percentile risk modeling is detailed below:

```mermaid
flowchart TD
    Raw[Raw CSV Data] --> Filter[GPS Bounding Box Filter<br>12.7 ≤ Lat ≤ 13.2, 77.3 ≤ Lon ≤ 77.9]
    Filter --> Parse[Parse UTC Timestamps<br>Convert to Asia/Kolkata]
    Parse --> ScoreRecord["Record Impact Scoring<br>Impact = (Severity × Vehicle Weight) + Junction Bonus"]
    
    ScoreRecord --> DBSCAN["DBSCAN Spatial Clustering<br>eps = 150m (Haversine)<br>min_samples = 30"]
    DBSCAN --> BuildProfiles[Aggregate Zone Profiles]
    
    BuildProfiles --> PII["Compute Parking Impact Index (PII)<br>PII = 0.40*Volume + 0.20*Severity + 0.20*Junction(Gated) + 0.10*Recurrence + 0.10*Vehicle"]
    PII --> Risk[Assign Percentile-Based Risk Level<br>🔴 Critical / 🟠 High / 🟡 Medium / 🟢 Low]
    
    PII & Risk --> Temp["Temporal Aggregation<br>Peak hours, Weekdays, Heatmaps"]
    PII & Risk --> Repeat["Repeat Offenders Aggregation<br>Group by Vehicle & Tiering"]
    
    Temp --> Dash[Streamlit Dashboard Rendering]
    Repeat --> Dash
```

---

## Technical Specifications & Formulas

### 1. Record-Level Impact Scoring
To quantify the traffic and congestion impact of each parking infraction, a record-level impact score is calculated:

$$\text{Impact Score} = (\text{Violation Severity} \times \text{Vehicle Weight}) + \text{Junction Bonus}$$

#### Violation Severity Weights (Scale 1–10)
Indicates how severely a specific violation type obstructs the flow of traffic:
| Violation Type | Severity Score |
| :--- | :---: |
| Double Parking | 10 |
| Parking Near Traffic Light or Zebra Crossing | 9 |
| Parking Near Road Crossing | 9 |
| Parking in a Main Road | 8 |
| Wrong Parking | 7 |
| Parking Opposite to Another Parked Vehicle | 7 |
| Parking on Footpath | 6 |
| Parking Near Bus Stop / School / Hospital | 6 |
| No Parking | 5 |
| Parking Other Than Bus Stop / Default | 4 |

#### Vehicle Congestion Weights (Scale 1–5)
Represents the physical size footprint of the offending vehicle:
| Vehicle Type | Congestion Weight |
| :--- | :---: |
| Tanker / Private Bus | 5 |
| LGV (Light Goods Vehicle) / Maxi-Cab | 4 |
| Van / Goods Auto | 3 |
| Car / Passenger Auto | 2 |
| Motor Cycle / Scooter / Moped / Default | 1 |

#### Junction Bonus (+3)
If a violation is within proximity of a designated junction (where traffic blockage has cascading queueing implications), a constant bonus of $+3$ is appended to the impact score.

---

### 2. Spatial Hotspot Detection (DBSCAN)
We apply **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** to identify spatial hotspots of violations. Coordinates are converted to radians to compute geographic distances via the **Haversine formula**.

* **Epsilon ($eps$):** $150\text{ meters}$ (equivalent to $\approx 2.354 \times 10^{-5}$ radians).
* **Min Samples ($min\_samples$):** $30$ violations.
* **Outcome:** Identifies 266 clustered zones, filtering out isolated random infractions as noise points.

---

### 3. Parking Impact Index (PII)
Every clustered hotspot zone is scored and ranked using the **Parking Impact Index (PII)**, a weighted metric mapping to a $0–100$ scale:

$$\text{PII} = (c_{\text{volume}} \times 0.40) + (c_{\text{severity}} \times 0.20) + (c_{\text{junction\_gated}} \times 0.20) + (c_{\text{recurrence}} \times 0.10) + (c_{\text{vehicle}} \times 0.10)$$

Where each component is normalized to a $0-100$ scale:
* **$c_{\text{volume}}$:** Min-max normalized count of total violations in the zone.
* **$c_{\text{severity}}$:** Min-max normalized average record-level impact score.
* **$c_{\text{junction\_gated}}$:** Normalized percentage of violations near a junction, gated such that zones with $< 500$ total violations score $0$ (preventing low-volume areas from ranking high).
* **$c_{\text{recurrence}}$:** Normalized active days score (representing how consistently infractions occur over the temporal span).
* **$c_{\text{vehicle}}$:** Normalized weight score of the dominant vehicle type.

#### Risk Classification
Hotspot zones are categorized into risk tiers using percentile boundaries on the calculated PII:
* 🔴 **CRITICAL:** $\text{PII} \ge 75\text{th percentile}$
* 🟠 **HIGH:** $50\text{th percentile} \le \text{PII} < 75\text{th percentile}$
* 🟡 **MEDIUM:** $25\text{th percentile} \le \text{PII} < 50\text{th percentile}$
* 🟢 **LOW:** $\text{PII} < 25\text{th percentile}$

---

### 4. Repeat Offender Tiering
Offenders are grouped by vehicle registration number and categorized into actionable enforcement tiers:
* 🔴 **Chronic Offenders:** $\ge 20$ violations
* 🟠 **Frequent Offenders:** $10–19$ violations
* 🟡 **Repeat Offenders:** $5–9$ violations
* 🟢 **Occasional Offenders:** $< 5$ violations

---

## Dataset

The raw dataset (104 MB) contains over 298,277 parking violation records.

* **Download Link:** [ASTraM Violation Records — Google Drive](https://drive.google.com/drive/folders/1b_mNkSGSLRn79pzRD1MDF4lCxEz3RvKx?usp=share_link)
* **Configuration:** Place the downloaded CSV file in the path:
  ```
  dataset/jan to may police violation_anonymized791b166 (1).csv
  ```

---

## Setup & Installation

### 1. Install Dependencies
Ensure you have Python 3.8+ installed. Install the required libraries:
```bash
pip3 install -r requirements.txt
```

### 2. Configure Environment Variables
Create a `.env` file in the project root to authenticate map requests:
```env
MAPPLS_API_KEY=your_mapmyindia_api_key_here
```

### 3. Run the Data Pipeline
Execute the master pipeline script to load, clean, cluster, and compute temporal/PII scores:
```bash
python3 run_pipeline.py
```
This generates all processed files inside `data/processed/`.

### 4. Launch the Dashboard
Run the Streamlit application to access the intelligence console:
```bash
streamlit run dashboard/app.py
```
Open [http://localhost:8501](http://localhost:8501) in your browser.

---

## Project Structure

```
├── dataset/                         # Raw ASTraM violation data (download separately)
├── pipeline/
│   ├── 01_clean_and_score.py        # Data cleaning & Record-level scoring
│   ├── 02_cluster_hotspots.py       # DBSCAN spatial clustering & zone profiling
│   ├── 03_pii_scoring.py            # PII scoring, risk levels, and ranking
│   ├── 04_temporal_analysis.py      # Hourly, daily, & monthly aggregations
│   └── 05_repeat_offenders.py       # Repeat offender profiling and tiering
├── dashboard/
│   ├── app.py                       # Streamlit dashboard application (6 tabs)
│   └── patrol_allocation.py         # Patrol deployment planner engine
├── data/processed/                  # Generated by pipeline (Git ignored)
├── run_pipeline.py                  # Master pipeline runner script
├── requirements.txt                 # Project library dependencies
└── .env                             # Environment keys (Git ignored)
```

---

## Key Analytics & Results

* **Hotspot Zones Detected:** 266 distinct clusters mapped across Bengaluru.
* **Top Hotspot Zone:** KR Market Junction (Rank 1, 🔴 Critical Risk, 82,081 violations).
* **Chronic Offenders:** 3,489 vehicles flagged as High Priority enforcement (5+ violations).
* **Occasional Repeat Offenders:** 32,084 vehicles (2–4 violations).
* **Peak Infraction Window:** 10:00 AM – 4:00 PM (Afternoons).
* **Worst Day of Week:** Sunday (highest commercial area congestion spillover).
* **Top Enforcement Jurisdiction:** Upparpet Police Station.
