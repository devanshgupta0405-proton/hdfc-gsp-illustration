# hdfc-gsp-calc

A benefit illustration calculator for **HDFC Life Guaranteed Savings Plan (UIN 101N131V04)**, built in Python and pandas as a personal learning project.

It takes a policyholder's age, premium payment term (PPT), policy term (PT), premium and payment mode, and produces a year-by-year illustration in the style of the insurer's official Benefit Illustration (BI).

> **Status:** work in progress. **Limited Pay only.** Single Pay is not yet covered.

## What it calculates

For each policy year:

| Column | Rule |
|---|---|
| Annualised premium | Annual premium for the PPT, then 0 |
| Maturity benefit | Sum Assured on Maturity (SAM) in the final year |
| Death benefit | Highest of 10 x annualised premium, 105% of premiums paid (excluding modal loading), and SAM |
| Guaranteed Surrender Value (GSV) | GSV factor for the policy year x total premiums paid (including modal loading); 0 in year 1 and in the maturity year |

Modal premiums use the policy's conversion factors (half-yearly 0.507, quarterly 0.255, monthly 0.086), with the instalment rounded to a whole rupee.

## Validation

The output was compared, column by column, with two illustrations generated from HDFC Life's illustration tool:

| Case | Age | PPT / PT | Mode | Annual premium | SAM | Result |
|---|---|---|---|---|---|---|
| 1 | 21 | 5 / 10 | Annual | 72,055 | 5,00,000 | All columns match |
| 2 | 32 | 5 / 10 | Quarterly | 36,313.7 (shown as 36,314) | 2,50,000 | All columns match |

The reference PDFs are not included in this repository.

## Known limitations

- **SAM rates are not public.** Neither the brochure nor the policy document publishes a SAM rate table. SAM is therefore an **input**, with a small dictionary of known data points as a fallback.
- **Special Surrender Value (SSV)** is set by the insurer and is not published, so the surrender benefit shown is the GSV only.
- Only PT 10 has been checked against a real illustration so far. The GSV factors for PT 12, 15 and 20 come from the policy document and are not yet validated the same way.
- Paid-up, lapse and revival values are not modelled.
- No input validation yet (eligible ages, PPT/PT combinations, premium limits).

## How to run (Windows)

```
git clone https://github.com/devanshgupta0405-proton/hdfc-gsp-calc.git
cd hdfc-gsp-calc
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/05_illustration.ipynb`, edit the inputs cell and run all cells.

## Project structure

```
data/         GSV factor table (from the policy document, Appendix 1)
notebooks/    step-by-step notebooks: GSV tables, modal premium, benefits, illustration
```

## Sources

Product brochure and policy document for HDFC Life Guaranteed Savings Plan (UIN 101N131V04), both published by HDFC Life.

## Roadmap

- [ ] Wrap the calculation into a reusable `illustrate()` function
- [ ] Add more validation cases (monthly and half-yearly modes, other PPT/PT combinations)
- [ ] Add survival and other benefit columns to match the BI layout
- [ ] Input validation
- [ ] Single Pay

## Disclaimer

This is an independent educational project. It is **not affiliated with, endorsed by, or produced by HDFC Life**, it uses only publicly available product documents, and its output must not be used as an actual benefit illustration or for any customer-facing purpose.
