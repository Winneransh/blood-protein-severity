# Blood protein signatures of disease severity

Exploratory analysis of 894 serum proteins in 86 patients (Healthy, Other illness, Mild and Severe disease): which proteins track disease severity, and which only reflect being ill?

- [`executive_summary.pdf`](executive_summary.pdf): 1-page summary with 3 charts
- [`severity_proteomics_analysis.ipynb`](severity_proteomics_analysis.ipynb): full analysis, with outputs

## Run it

The input data is not in this repository. Put `patients.csv` and `proteins.csv` in a `data/` folder next to the notebook, then:

```bash
pip install numpy pandas scipy matplotlib scikit-learn statsmodels jupyter
python3 -m jupyter nbconvert --to notebook --execute --inplace severity_proteomics_analysis.ipynb
```

It takes about a minute and writes charts to `figures/` and result tables to `tables/`.
