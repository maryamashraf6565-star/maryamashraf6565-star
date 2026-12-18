# Hi, I'm Mariam Ashraf 👋

Third-year Computer Science student at AASTMT (GPA 3.68/4.00). I build ML models from scratch, test them honestly on data they have never seen, and ship them as tools people can use. I document what I learn in every repo.

## 🛰️ Featured: Nile Farmland Watch

**[delta-farmland-change-risk-detection](https://github.com/maryamashraf6565-star/delta-farmland-change-risk-detection)**: early warning for farmland loss in the Nile Delta, built from free satellite data. Team project, CS366 Intro to AI.

My part: **the change and risk models, their evaluation, and the weekly alert delivery**.

- **Change model:** Random Forest on Google AlphaEarth satellite embeddings finds farm squares that became buildings (2017→2023). It scores **F1 0.725 on regions it never saw** (leave-one-region-out with nested tuning). A random split would have shown 0.79, so I didn't use one.
- **Checked by people, not just by labels:** **87%** of the model's top 200 squares were real new buildings. On a 298-square gold set with design weighting, precision is **0.89** and recall **0.26**. I traced the low recall back to the weak labels, not the model.
- **Risk model:** XGBoost tested forward in time like a real forecast. The 10% riskiest squares caught **27.9% / 20.5%** of the next period's new buildings, against 10% by chance. Scores are calibrated with isotonic regression.
- **Weekly alerts:** a GitHub Actions job runs Google Earth Engine every Sunday on 4 regions. It emails the newly confirmed alerts with before/after Sentinel-2 pictures and feeds a Streamlit dashboard in **English and Arabic**. The dashboard's "Real / Not" buttons turn field checks into new labels.

`Python` · `scikit-learn` · `XGBoost` · `Google Earth Engine` · `Sentinel-1/2` · `Streamlit` · `Folium` · `GitHub Actions`

## 📌 More ML projects

| Project | What it proves | Stack |
|---|---|---|
| [Bank Loan Approval Classifier](https://github.com/maryamashraf6565-star/bank_loaner_decider) | Built logistic regression **from scratch in NumPy** (100 epochs, lr 0.01); scored a held-out applicant at 76% approval probability. Shows I understand what happens *inside* `sklearn`. | Python, NumPy |
| [SMS Spam Detector](https://github.com/maryamashraf6565-star/Email_spam_detector) | 8,672-feature bag-of-words + Decision Tree on 5,572 messages. Achieved **94.8% accuracy** with only **1.8% false positives** on legitimate texts. Shows I care about real-world metrics. | Scikit-learn, Pandas |
| [NYC House Price Predictor](https://github.com/maryamashraf6565-star/house_price_detector) | Four-model feature ablation on 2,225 real NYC listings. Key insight: **borough identity adds 16 R² points**, while raw coordinates add only 1.7. Shows I can handle messy real data. | Scikit-learn, Pandas |

## 🔭 What I'm focused on
- **Honest evaluation:** spatial and temporal hold-outs, leakage checks, human-checked gold sets, and calibrated probabilities.
- **ML that reaches users:** scheduled pipelines, alerts and dashboards, not just notebooks.
- **Currently learning:** geospatial ML with satellite data, and active learning from user feedback.

## 🛠️ Tech I work with

**Languages:** Python, Java, C/C++, SQL, JavaScript
**ML:** NumPy, Pandas, Scikit-learn, XGBoost, Matplotlib, Seaborn
**Geospatial:** Google Earth Engine, Sentinel-1/2, GeoJSON, Folium
**Tools:** Git, GitHub Actions, Streamlit, PyQt6, Anaconda

## 📫 Reach me

- LinkedIn:[ [linkedin.com/in/mariamashraf-075a84317](https://linkedin.com/in/mariamashraf-075a84317)](https://www.linkedin.com/in/mariam-ashraf-075a84317/)
- Email: maritaha2006@gmail.com
- Cairo, Egypt

---

*Every project above has a README with run instructions and results. I keep them working, not just listed.*
