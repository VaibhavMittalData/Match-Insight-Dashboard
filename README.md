# 🏏 Match Insight Dashboard: India vs England Test Series Analytics

![Match Insight Dashboard Banner](assets/dashboard_banner.png)

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/excel)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)

An interactive, data-driven **Power BI Dashboard** analyzing ball-by-ball performances, partnership milestones, and team statistics from the India vs England Test Series. Utilizing detailed ball-by-ball datasets, this project uncovers critical insights into batting flow, bowling impact, run rates, and crucial partnerships that shaped the outcomes of the matches.

---

## 🖥️ Dashboard Preview

![Match Insight Dashboard Mockup](assets/dashboard_mockup.png)

*Interactive visual mockup of the Match Insight Dashboard, illustrating run distributions, bowler-vs-batter match-ups, and session stats.*

---

## 🚀 Key Features

- 📊 **Dynamic Innings Selection**: Instantly toggle between different innings, teams, batters, and bowlers.
- 🤝 **Partnership Tracker**: Detailed analysis of partnerships, showing run contributions, balls faced, and run-rate progression.
- 📉 **Over-by-Over Run Rate**: Visualise the momentum shifts during each session of the Test matches.
- 🎯 **Bowler & Batter Matchups**: Dive deep into which bowler dominated which batsman, highlighting dot balls, boundaries, and dismissals.
- 📈 **Aggregated Series Insights**: A comprehensive compiled analysis combining statistics from both Test matches to show series-level performance.

---

## 📁 Repository Structure

```directory
Match-Insight-Dashboard/
│
├── 1sttest/                  # Ball-by-ball data for the 1st Test Match
│   ├── India1stinnings.csv
│   ├── India2ndinnings.csv
│   ├── Eng1stinnings.csv
│   └── Eng2ndinnings.csv
│
├── 2ndtest/                  # Ball-by-ball data for the 2nd Test Match
│   ├── India1stinnings2.csv
│   ├── India2ndinnings2.csv
│   ├── Eng1stinnings2.csv
│   └── Eng2ndinnings2.csv
│
├── Combine/                  # Compiled combined logs of both Tests
│   ├── India1stinnings.csv
│   ├── India1stinnings2.csv
│   ├── India2ndinnings.csv
│   ├── India2ndinnings2.csv
│   ├── Eng1stinnings.csv
│   ├── Eng1stinnings2.csv
│   ├── Eng2ndinnings.csv
│   └── Eng2ndinnings2.csv
│
├── assets/                   # README media assets
│   ├── dashboard_banner.png
│   └── dashboard_mockup.png
│
├── Dashboard.pbix            # Master Power BI Dashboard File
├── Linechart.xlsx            # Source data for run progression lines
├── Patnership_Details_test_1.xlsx
├── Patnership_table_2.xlsx
└── README.md
```

---

## 🛠️ Tech Stack & Tools

- **Power BI Desktop**: Used for data modeling, creating star schema relationships, DAX (Data Analysis Expressions) calculations, and crafting custom interactive charts.
- **Power Query**: Used for data cleaning, transforming ball-by-ball outcome columns, and merging test innings data.
- **Microsoft Excel / CSV**: Raw data source tracking over-by-over ball results, outcomes, batter, bowler, and run logs.

---

## 📖 How to Open and Explore

To view the interactive dashboard locally:

1. **Prerequisites**: Ensure you have [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
2. **Clone the Repository**:
   ```bash
   git clone https://github.com/VaibhavMittalData/Match-Insight-Dashboard.git
   cd Match-Insight-Dashboard
   ```
3. **Open the File**: Double-click on `Dashboard.pbix` to launch the dashboard in Power BI.
4. **Refresh Connections** *(Optional)*: If prompted to locate data sources, link them to the local CSV/Excel files in the repository.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/VaibhavMittalData/Match-Insight-Dashboard/issues) if you have suggestions.
