# Traffic Analytics for the Port Authority of NY & NJ Tunnels and Bridges

Graduate capstone, BANL-6900-01, University of New Haven (Fall 2026), Group 5.
Team: Emine Akgul, Kamalika Chinnathambi Jaganathan, Vedapriya Nakka, Nista Sunuwar, Reshma Shaik.

## What this project does
Using the complete census of 1,454,450,250 eastbound vehicle crossings (Jan 2013 to May 2025) at six Port Authority crossings, we answered six business questions:

1. Which factors explain traffic (crossing, year, month, weekday, weather, holidays)?
2. How have toll violations changed by year, month, week and crossing?
3. When are the busiest times, and how do holidays, weather and NYC events affect traffic?
4. Did the 2025 congestion pricing program shift traffic by facility?
5. What does traffic look like for 2026 to 2030?
6. Can the selected forecasting model (H2O AutoML gradient boosting) be rebuilt and explained?

Every table reconciles to the raw totals (1,454,450,250 vehicles; 81,105,494 violations) with zero difference.

## My contribution (Reshma Shaik)
- **PPR1, data-quality audit:** independently rebuilt the integrated dataset from the raw files and matched all 192 rows; corrected the bus-terminal monthly aggregation (sampled Wednesdays averaged instead of summed); tested the 2% sample against full counts; flagged 7 inconsistent speed rows.
- **PPR2, modeling:** built Model 3 (12-year monthly traffic estimator, H2O AutoML with a Python replication; test R-squared 0.994, cross-validated R-squared 0.985) and the Model 2 analysis comparing a same-day check with a night-before warning for unusually quiet days.
- My two individual reports are in this repository: `Reshma_Shaik_PPR1-2.pdf` and `Reshma_Shaik_PPR2_Individual_Report.pdf`.

## Files in this repository
- **Final project report** (`...Project Document.pdf`) and **Project Resources** (`...Project Resources.pdf`)
- **Final presentation** (`...Presentation.pptx`)
- **Power BI dashboard** (`...Dashboard.pbix`, one page per question, data embedded) and a PDF export (`...Dashboard.pdf`)
- **Dataset folder:** results workbook, H2O and Python notebook PDFs, and the AutoML input files

To explore the dashboard, open the `.pbix` file in Power BI Desktop, or read the PDF export.

## Notes
- The raw Port Authority records were supplied for the course and are not included.
- This is a group academic project; see the final report for each member's contribution.
