# [Project Title — e.g., Swiss Healthcare Costs Evolution (2006–Present)]

## 1. Research Question & Overview
> *"[Insert your final research question here — e.g., How has the evolution of healthcare costs in Switzerland since 2006 been distributed across different types of providers, and which category drives the largest share of the overall increase?]"*

**Short Description:**
[Briefly explain in 2-3 sentences what the project does, why it matters, and what the end-user can explore in the dashboard.]

---

## 2. Team Members & Responsibilities
| Role / Pillar | Lead | Reviewer |
| :--- | :--- | :--- |
| **1. Source & Provenance** | [Name] | [Name] |
| **2. Logic & Computation** | [Name] | [Name] |
| **3. Product (Dashboard/App)** | [Name] | [Name] |
| **4. Environment & Handover** | [Name] | [Name] |

---

## 3. Data Source & Provenance
* **Provider:** Swiss Federal Statistical Office (FSO / OFS)
* **Dataset ID:** `CH1.COU,DF_COU_HEALTH_COSTS,1.0.0`
* **API Endpoint:** `https://disseminate.stats.swiss/rest/data/...`
* **Retrieval Date / Snapshot:** [Insert date of the saved raw snapshot, e.g., YYYY-MM-DD]
* **Key Dimensions Used:** [List the meaning of the codes you kept, e.g., `S_1` = Hospitals, `F_1` = Social Insurance, etc.]

---

## 4. Repository Structure
```text
├── data/
│   ├── raw/                 # Unmodified API snapshots
│   └── processed/           # Cleaned data with computed metrics
├── src/
│   ├── api_loader.py        # Script to fetch data from FSO API
│   ├── transform.py         # Data cleaning & cost evolution calculations
│   └── checks.py            # Automated validation & sanity checks
├── app/
│   └── main.py              # Interactive dashboard application
├── requirements.txt         # Python dependencies
└── README.md                # Project documentation
```

---

## 5. Setup & Run Instructions (Fresh Clone)
Follow these steps to reproduce the project from scratch on a clean environment:

1. **Clone the repository:**
   ```bash
   git clone [INSERT_GITHUB_REPO_URL]
   cd [INSERT_REPO_FOLDER_NAME]
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the data pipeline & validation checks:**
   ```bash
   python src/api_loader.py
   python src/transform.py
   python src/checks.py
   ```

4. **Launch the dashboard:**
   ```bash
   streamlit run app/main.py
   ```

---

## 6. Verification & Known Limitations
* **Validation Check:** [Explain how you verified your calculations against an official FSO figure — e.g., "Total costs for 2022 match the official FSO press release of CHF XX billion."]
* **Limitations / Assumptions:** [Mention any missing years, inflation adjustments not applied, or specific filters used.]
