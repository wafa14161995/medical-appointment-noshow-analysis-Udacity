# Medical Appointment No-Show Analysis

An exploratory data analysis of over 110,000 medical appointments from public
hospitals in Brazil, investigating which factors are associated with patients
missing their scheduled appointments.

## Project Overview

This project examines a single dependent variable — whether a patient shows up
for their appointment (`no_show`) — and explores how several independent
variables relate to it.

## Research Questions

1. Does patient age affect the likelihood of missing an appointment?
2. Does receiving an SMS reminder affect the no-show rate? Does enrollment in
   the Scholarship (welfare) program affect it?
3. Do age and SMS reminders interact — does the SMS effect hold across
   different age groups?

## Key Findings

- The overall no-show rate is about 20%.
- Younger patients (19–35) miss appointments most often (~24%), while older
  patients (56–75) are the most reliable (~15%).
- Counterintuitively, patients who received an SMS reminder had a *higher*
  no-show rate than those who did not — likely because reminders are sent for
  appointments booked further in advance, which are more prone to being missed.
- The multivariate view confirms the SMS pattern holds across every age group.

## Tools & Libraries

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## Files

- `Investigate_a_Dataset.ipynb` — the full analysis notebook
- `noshowappointments.csv` — the raw dataset used in the analysis
## Note

This analysis is exploratory and descriptive. All findings represent
associations, not causal relationships.
