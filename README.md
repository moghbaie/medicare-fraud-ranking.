# Medicare provider fraud ranking

Which Medicare providers should be audited first, when only a few percent can be reviewed?

This project ranks over a million providers a year by fraud risk, using only public data, and compares the result with a simple billing-outlier rule.

## Result

Replaying six years of annual audits (654 providers later excluded for fraud, nobody audited twice):

| Fraud caught before exclusion | Random | Billing rule | Model |
|---|---|---|---|
| Audit 1% of providers a year | 2.3% | 13.5% | **32.9%** |
| Audit 5% of providers a year | 10.8% | 29.1% | **55.2%** |

Catches typically come four years before the exclusion.

## Approach

- **Data:** CMS Medicare Part B and Part D files (features) and the OIG exclusion list (labels), joined by provider ID.
- **Model:** LightGBM with positive-unlabeled bagging, because providers without a fraud record are not proven clean.
- **Leakage control:** training uses only what was known on each scoring date, a one-year gap comes before the label window, and billing trends are left out so the model cannot simply spot providers who are already winding down.

## Limits

- Labels show who was caught, not everyone who committed fraud. Dates are exclusion dates, not fraud dates.
- The test periods were reused while designing the model, so real-world results are likely somewhat lower.
- A high score is a reason to look, not evidence of fraud.

## Run it

Python 3.12. The first run downloads several large CMS files and keeps about 2 GB in `data/`. A full run takes roughly 15 minutes after that.

```
pip install -r requirements.txt
jupyter notebook medicare_fraud_ranking.ipynb
```
