# Credit risk, market risk and anti-money laundering

MBA FinTech · GTU FT 14

These notebooks estimate how much a lender could lose, how a portfolio responds to shocks and how many payment alerts an investigation team would need to review.

| Notebook | What it does | Run |
| --- | --- | --- |
| [Credit risk](notebooks/01-credit-risk-expected-loss.ipynb) | Compare default classifiers and rank exposures by expected loss using a 40% loss given default. | [Open in Colab](https://colab.research.google.com/github/chaudhariganesh2004-creator/financial-risk-and-aml/blob/main/notebooks/01-credit-risk-expected-loss.ipynb) |
| [Market risk](notebooks/02-market-risk.ipynb) | Estimate one-day historical VaR at 95% and 99%, then apply two market shocks. | [Open in Colab](https://colab.research.google.com/github/chaudhariganesh2004-creator/financial-risk-and-aml/blob/main/notebooks/02-market-risk.ipynb) |
| [AML monitoring](notebooks/03-aml-transaction-monitoring.ipynb) | Compare three alert rules with class-weighted logistic regression on a sample of GBP payments. | [Open in Colab](https://colab.research.google.com/github/chaudhariganesh2004-creator/financial-risk-and-aml/blob/main/notebooks/03-aml-transaction-monitoring.ipynb) |

## What the saved runs show

| Exercise | Data | Finding |
| --- | --- | --- |
| Credit loss | [Credit Risk Dataset](https://www.kaggle.com/datasets/laotse/credit-risk-dataset) | Random forest caught 70.66% of defaults. Estimated loss across the test set was 6.19 million currency units. |
| Market stress | Yahoo Finance via yfinance, 2022–2025 | The equal-weight portfolio lost 11.25% in the equity crash scenario and 0.50% in the banking shock with a gold rally. |
| Transaction alerts | [Synthetic SAML-D payments](https://www.kaggle.com/datasets/berkanoztas/synthetic-transaction-monitoring-dataset-aml) | The classifier caught 50% of labelled suspicious test payments at 0.42% precision. Most alerts were false positives. |

### Portfolio correlations

![Daily return correlations for Nifty 50, Reliance, HDFC Bank and a gold ETF](assets/asset-correlations.png)

In the saved sample, the gold ETF had near-zero daily return correlation with the three equity exposures. The stress tests specify shocks directly, so their results depend on the scenario assumptions.

## Running with sample data

Set `DEMO_MODE = True` in the first cell of each notebook to generate sample data. In the AML notebook, **skip the second code cell** that starts with `# Install KaggleHub`. It requests the full source file even in demo mode. The following cell generates the sample.

For a full run, leave demo mode off. The AML notebook samples GBP payments in chunks and caps the sample at 250,000. The dashboard reports rule performance for the full sample and model performance for the test split. The two figures use different denominators.

The notebooks save CSV files with the prefixes `credit_`, `market_` and `aml_`. Values in the credit notebook’s closing commentary refer to its saved run. Check the calculated tables after changing inputs.

## Get started

Open a Colab link above and run the cells in order with internet access. Follow the sample data instructions above for an offline exercise after installing the packages.

```bash
git clone https://github.com/chaudhariganesh2004-creator/financial-risk-and-aml.git
cd financial-risk-and-aml
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open a file under `notebooks/`. The notebooks fetch their own data. The saved charts and metrics illustrate coursework results and should only be used for learning.

---

**FinTech notebook series** · [FT 06](https://github.com/chaudhariganesh2004-creator/credit-risk-machine-learning) · [FT 08](https://github.com/chaudhariganesh2004-creator/credit-scoring-and-customer-segmentation) · [FT 11](https://github.com/chaudhariganesh2004-creator/fintech-trading-fraud-robo-advisory) · **FT 14**
