# Bangladesh Secondary Schools: SQL Analysis with DuckDB

This project uses SQL in DuckDB to analyse public data on more than 32,000 secondary schools, colleges and madrasahs in Bangladesh. The EMIS portal splits these institutions across several overlapping lists, so the code merges them into one list with a single row for each institution. It then checks the 2023 and 2024 SSC results for errors and missing entries before comparing pass and A+ rates by region, school type, staffing, facilities and year.

## Structure

```
emis-school-analysis/
├── README.md
├── .gitignore
├── emis_school_analysis.ipynb          # loads, cleans and analyses the data
├── input/                              # cleaned EMIS CSV files
└── output/                             # DuckDB database and cleaned tables
```

## Requirements

Python 3.10 or later and Jupyter, with these packages:

```
pip install duckdb jupysql jupyter
```

## Data

The project uses public reports from the Education Management Information System (EMIS) of the Directorate of Secondary and Higher Education, Bangladesh (https://emis.gov.bd). The reports were converted to CSV, and phone numbers, email and web addresses were removed. The files are in `input/`:

- `institutes_mpo.csv`  MPO-listed institutes
- `institutes_non_mpo.csv`  non-MPO institutes
- `institutes_govt.csv`  MPO not applicable, mostly government
- `institutes_boys_only.csv`  boys' institutes
- `institutes_girls_only.csv`  girls' institutes
- `institutes_coed_combined.csv`  co-ed, combined classes
- `institutes_coed_separate.csv`  co-ed, separate classes
- `ssc_results_2023.csv`, `ssc_results_2024.csv`  SSC results by group
- `institute_basic_stats_2023.csv`, `institute_basic_stats_2024.csv`  teachers, students and rooms
- `ict_facilities_2023.csv`, `ict_facilities_2024.csv`  electricity, internet and computers
- `student_enrolment_2023.csv`, `student_enrolment_2023_2024.csv`  total students

Set the `root` folder at the top of `emis_school_analysis.ipynb` before running the project.
