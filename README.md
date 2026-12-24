# Female education and fertility: Nigeria, Niger and Senegal, 2000–2023
## Research question
I am studying female education and fertility. I want to see how female education is associated with fertility in Nigeria, Senegal and Niger from 2000 to 2023. It matters because when women are educated, they can have the power to decide for themselves. Many girls do not go to school because some of them get pregnant, and some of them are sent to go for child labour.

## Data
- **Source:** World Bank, World Development Indicators (API), downloaded on 8 December 2026
- **Indicators:**
  - `SP.DYN.TFRT.IN`: Fertility rate, total (births per woman)
  - `SE.SEC.ENRR.FE`: School enrolment, secondary, female (% gross)
- **Countries:** Niger (NER), Nigeria (NGA), Senegal (SEN)
- **Years:** 2000–2023 (72 country-years)
- **Missing values:** fertility has none. Girls' secondary enrolment is missing for 16 country-years:
  - Niger: 2018, 2019, 2020, 2021, 2022
  - Nigeria: 2003, 2017, 2019, 2022
  - Senegal: 2003, 2007, 2009, 2015, 2016, 2017, 2018
  - Missing values were not filled in. They are left out of the charts and calculations.

## Method
Descriptive analysis in Python:
1. Download both indicators from the World Bank API and join them by country and year
2. Check for missing values
3. Line charts of each indicator over time
4. Scatter plot of fertility against girls' secondary enrolment (56 country-years with both values)
5. Summary table for 2000, 2010 and 2023
6. Pearson correlation between the two indicators, for all countries together and for each country

The results describe association only. They do not show that one indicator causes the other.

## Files
| File | What it is |
|---|---|
| `paper.pdf` | Final article (PDF) |
| `Analysis.ipynb` | Jupyter notebook with all the code |
| `project_data.csv` | Joined data table (country, year, fertility rate, girls' secondary enrolment) |
| `table1_summary.csv` | Summary table for 2000, 2010 and 2023 |
| `fig1_fertility.png` | Figure 1: Total fertility rate, 2000–2023 |
| `fig2_girls_school.png` | Figure 2: Girls' secondary school enrolment, 2000–2023 |
| `fig3_fertility_vs_school.png` | Figure 3: Fertility rate vs girls' secondary enrolment |
| `requirements.txt` | Python packages and versions used |

## How to run
1. Install Python 3.12 (checked with Python 3.12.10)
2. Install the packages: `pip install -r requirements.txt`
3. Start Jupyter: `python -m notebook`
4. Open `Analysis.ipynb` and choose **Kernel → Restart Kernel and Run All Cells**

An internet connection is needed, because the notebook downloads the data from the World Bank API. Running it creates the CSV files and the three figures listed above.

## Use of AI tools
I used Claude (Anthropic) as coding assistance for the Python code in `Analysis.ipynb`: downloading the World Bank data, joining the tables, checking missing values, making the charts, the summary table and the correlations. It also explained the code and Python errors to me step by step.

How I checked the results: I restarted the kernel and ran all cells from the start without errors, checked that the data has 72 rows (3 countries × 24 years) and 16 missing values, and compared values in my tables with the World Bank website.

AI was not used to write the article, its interpretation of the results, or its references.
