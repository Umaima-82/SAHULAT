# SAHULAT

# Sahulat Data Cleaning Project

## Project Overview
This project focuses on cleaning and analyzing messy data provided for the Sahulat Hackathon. Three datasets were used: Bookings, Customers, and Payments.

## Datasets
- Bookings Dataset
- Customers Dataset
- Payments Dataset

## Data Cleaning Process
- Checked missing values and duplicate records.
- Removed duplicate rows.
- Standardized area names.
- Converted date columns into datetime format.
- Handled missing and invalid booking prices.
- Filled missing customer email values.
- Cleaned and converted payment amounts into numeric format.
- Standardized payment methods and booking statuses.

## Cleaned Datasets
- bookings_cleaned.csv
- customers_cleaned.csv
- payments_cleaned.csv

## Cleaning Results

| Dataset | Original Rows | Cleaned Rows |
|---|---:|---:|
| Bookings | 8133 | 8073 |
| Customers | 1225 | 1200 |
| Payments | 5088 | 5088 |

All cleaned datasets were checked for missing values and duplicate records.

## Data Visualization
The project includes:
- Bookings by Area
- Bookings by Status
- Payment Methods Distribution

## Dashboard
An interactive dashboard was developed using Streamlit to explore the cleaned datasets, view key information, and understand data patterns.

## Technologies Used
- Python
- Pandas
- Streamlit
- Matplotlib

## How to Run the Project

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the dashboard:

```bash
streamlit run app.py
```

## Conclusion
The project transforms messy datasets into clean, structured, and usable data. The cleaned files and interactive dashboard help present the results clearly.
