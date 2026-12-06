# Do Trade Agreements Diversify Trade with Resource-Rich Partners?

Replication code for:

Akkad, Mohamad. 2026. "Do Trade Agreements Diversify Trade with Resource-Rich Partners? Evidence from Korea's Free
Trade Agreements." Working paper.
[ResearchGate](https://www.researchgate.net/publication/418525339_Do_Trade_Agreements_Diversify_Trade_with_Resource-Rich_Partners)
· [PDF](Akkad_2026_Trade_Agreements_Resource_Rich_Partners.pdf)

## Notebooks

Run in order.

| Step | Notebook | Inputs | Output |
|---|---|---|---|
| 1 | `Beyond_Oil_Step1_Descriptive.ipynb` | BACI (downloaded) | `korea_partner_trade.csv.gz` |
| 1b | `Beyond_Oil_Step1b_Descriptive.ipynb` | `korea_partner_trade.csv.gz` | Tables 4–5, Figures 1–3, BACI values in Table A1 |
| 2a | `Beyond_Oil_Step2a_Gravity_Replication.ipynb` | `tradepolicy` data (downloaded) | Replication of Yotov et al. (2016), Section 5.5 |
| 2b | `Beyond_Oil_Step2b_Korea_Gravity.ipynb` | BACI, RTA database (downloaded) | Table 6, coefficients in Table 7, Figure 5, robustness checks; `global_panel_2000_2024.csv.gz` |
| 2c | `Beyond_Oil_Step2c_Placebo_Worldwide.ipynb` | `global_panel_2000_2024.csv.gz`, `korea_partner_trade.csv.gz` | Placebo p-values in Table 7, Figure 4, Tables 8–9 |
| 2d | `Beyond_Oil_Step2d_Sensitivity.ipynb` | `global_panel_2000_2024.csv.gz`, `korea_partner_trade.csv.gz` | Table 10 and related results in Sections 7.2 and 7.6 |

The notebooks were run on Google Colab. Steps 1 and 2b download the full BACI release (about 2–3 GB); Step 2b takes
30–60 minutes. Steps 2c and 2d implement PPML directly (IRLS with fixed effects projected out by sparse least squares);
the estimates match PyFixest to the third decimal.

## Requirements

Python 3.10+, pandas, NumPy, SciPy, Matplotlib, PyFixest (Steps 2a and 2b), pyreadr (Step 2a). See `requirements.txt`.

## Data

- CEPII BACI, HS 1992, release 202601 (Gaulier and Zignago 2010). https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37
- Mario Larch's Regional Trade Agreements Database (Egger and Larch 2008), release of 11 January 2026.
  https://www.ewf.uni-bayreuth.de/en/research/daten/01rta-data/index.html
- `tradepolicy` R package (Vargas Sepúlveda), data from Yotov, Piermartini, Monteiro and Larch (2016).
- Official Korean trade statistics for Appendix Table A1: K-stat, Korea International Trade Association
  (https://stat.kita.net), trade by country, January–December 2024.

The data are not redistributed here; the notebooks download them from the providers.

## License

Code: MIT. Data remain subject to the providers' terms.
