# Bihar Assembly Election 2025 – Power BI Analysis

📊 **Data-driven analysis of the Bihar Assembly Election (2025)** using official data from the **Election Commission of India (ECI)**.  
This project demonstrates end-to-end **data collection, cleaning, modeling, DAX, and dashboard storytelling** in Power BI.

---

## 🔍 Project Objective

To analyze Bihar Assembly Election results and uncover insights beyond winners and losers — focusing on **vote margins, close contests, party performance, voter demographics, and women representation**.

> *“Data doesn’t just tell who won — it reveals how close democracy really is.”*

---

## 📁 Data Source

- **Election Commission of India (ECI)** – Official constituency-level election data  
- Includes:
  - Candidate-wise results  
  - Party-wise performance  
  - Voter turnout & electors  
  - Gender-wise voting data  

---

## 🛠 Tools & Technologies

- **Power BI Desktop**
- **Power Query** (ETL & data cleaning)
- **DAX** (measures & calculations)
- **Microsoft Excel** (data validation)
- **GitHub** (version control & documentation)

---

## 📊 Key Analysis & KPIs

- 🏛 **Total Seats & Party Performance**
- 📈 **Seats Won vs Vote Share (%)**
- ⚖️ **Close Contests (< 5,000 votes) vs Comfortable Wins**
- 📉 **Average Winning Margin**
- 👩‍💼 **Women Candidates & Winners**
- 🗳 **Voter Turnout & Elector Analysis**
- 🧮 **NOTA & Vote Share Impact**

---

## 🧠 Key Insights

- Several constituencies were decided by **very small vote margins**
- A notable share of seats fall under **close contests**, highlighting electoral competitiveness
- Vote share does not always translate proportionally into seats
- Women representation remains limited despite participation

---

## 📂 Project Structure

ECI_BIHAR/
│
├── Dashboard/
│ └── Bihar_Election_2025.pbix
│
├── data/
│ └── cleaned_data.xlsx
│
├── DAX/
│ └── Measures.md
│
├── Screenshots/
│ └── Dashboard_Preview.png
│
└── README.md






## 🧮 Sample DAX Measures

DAX
Close Contest (<5000) =
CALCULATE (
    COUNTROWS ( 'Successful_Candidates' ),
    'Successful_Candidates'[Winning_Margin] < 5000
)

Close Contest % =
DIVIDE (
    [Close Contest (<5000)],
    [Total Constituency]
)


📸 Dashboard Preview

📂 Refer to the Screenshots folder for dashboard visuals.

🚀 Learnings & Skills Demonstrated

Real-world public data handling

Data modeling with fact & dimension tables

Writing optimized DAX measures

Analytical storytelling using dashboards

GitHub project documentation

🙋‍♂️ Author

Uday Kumar
📊 Aspiring Data Analyst | Power BI | SQL | Data Visualization

⭐ If you find this project useful, feel free to star the repository!

