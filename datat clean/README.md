
# Sahulat Data Cleaning Project

## Project Overview
This project focuses on cleaning and analyzing messy data from the Sahulat dataset. The project includes three datasets: Bookings, Customers, and Payments.

## Datasets
- Messy Bookings Data
- Messy Customers Data
- Messy Payments Data

## Data Cleaning Tasks
- Checked missing values and duplicate records.
- Removed duplicate rows.
- Standardized area names.
- Converted date columns into datetime format.
- Handled missing and invalid booking prices.
- Cleaned customer email values.
- Converted payment amounts into numeric format.
- Standardized payment methods and booking statuses.

## Final Cleaned Datasets
- bookings_cleaned.csv
- customers_cleaned.csv
- payments_cleaned.csv

## Data Cleaning Results

| Dataset | Original Rows | Cleaned Rows |
|---|---:|---:|
| Bookings | 8133 | 8073 |
| Customers | 1225 | 1200 |
| Payments | 5088 | 5088 |

All three cleaned datasets were checked for missing values and duplicate records.

## Data Visualization
The project includes charts for:
- Bookings by Area
- Bookings by Status
- Payment Methods Distribution

## Streamlit Dashboard
A Streamlit dashboard was created to explore the cleaned datasets and view charts and key information.

## Tools & Libraries
- Python
- Pandas
- Streamlit
- Matplotlib

## How to Run the Dashboard
Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the dashboard:

```bash
streamlit run app.py
```

## Conclusion
The messy datasets were cleaned, standardized, checked, and exported into separate CSV files for further analysis.

