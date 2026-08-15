<div align="center">

# 🕵️ AI/ML Mule Account Detection System

**Behavioral fraud detection for banking — catching mule accounts before the money moves.**

Built for the **PSB Cybersecurity, Fraud & AI Hackathon 2026** · Bank of India · IIT Hyderabad · DFS (MoF) · IBA

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![CatBoost](https://img.shields.io/badge/Model-CatBoost-orange)
![Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Hackathon%20Submission-purple)

</div>

---

## 📌 Overview

Mule accounts are legitimate bank accounts hijacked by fraudsters to receive, briefly hold, and forward stolen funds through layered chains before detection. Rule-based systems miss them because fraudsters learn fixed thresholds, channels are monitored in silos, and alerts fire without behavioral context.

This project detects mule accounts using a **behavioral signature** rather than static rules: mule accounts show **80–330× lower financial volume** than legitimate accounts — they receive a spike, forward it, and go quiet. A **CatBoost** classifier trained on 73 engineered behavioral features scores every account, and every flagged account ships with a signed **SHAP** explanation for audit and compliance.

## 🏆 Key Results

| Metric | Score | Benchmark |
|---|---|---|
| **AUPRC** | `0.8294` | Industry standard: 0.40–0.75 |
| **ROC-AUC** | `0.9928` | Near-perfect discrimination |
| **Recall @ threshold 0.17** | `90.1%` | 73 / 81 confirmed mules caught |
| **False alerts per mule** | `1.3` | Operationally viable for analyst review |

> On a 1:111 imbalanced dataset (81 mules in 9,082 accounts), the model catches 90% of mules while keeping analyst review down to ~171 flagged accounts total.

## ⚙️ Pipeline

```mermaid
flowchart LR
    A["9,082 Accounts
    3,924 Raw Features"] --> B["Leakage Removal
    & Preprocessing"]
    B --> C["Feature Selection
    73 Behavioral Signals"]
    C --> D["CatBoost Model
    AUPRC 0.8294"]
    D --> E["Risk Tiering +
    SHAP Reports"]
```

## 🧠 How It Works

1. **Leakage removal** — Three investigation-derived feature groups (prior fraud flags, investigation records, reporting-month artifacts) were identified and stripped out, since they only exist *after* an account is already flagged — keeping the model deployable on fresh, uninvestigated accounts.
2. **Feature selection** — Mann-Whitney U testing across ~3,880 engineered features narrowed the set to 73 statistically significant, non-redundant behavioral signals (p < 0.001, correlation-filtered).
3. **Model selection** — CatBoost was chosen over Logistic Regression, Random Forest, Isolation Forest, XGBoost, and LightGBM for its ordered boosting (resists overfitting on just 81 positive examples) and native PR-AUC optimization.
4. **Threshold tuning** — Instead of the default best-F1 threshold, the operating threshold (0.17) is tuned for **recall-first** decisioning, since missing one mule enables laundering of crores while a false alert only costs an analyst session.
5. **Explainability** — Every CRITICAL/HIGH-risk account gets a SHAP waterfall breakdown showing exactly which behavioral features drove the score.
6. **Hybrid architecture** — The ML model handles ~99% of accounts; a lightweight parallel rule layer catches rare account types underrepresented in training data (MSME accounts, elderly profiles, students with fresh loans).

## 📊 Model Comparison

| Model | AUPRC | ROC-AUC | Recall @ 0.17 |
|---|---|---|---|
| Logistic Regression | 0.3802 | 0.9650 | 38.3% |
| Random Forest | 0.6999 | — | — |
| Isolation Forest | 0.0258 | — | — |
| XGBoost | 0.8125 | 0.9863 | 70.4% |
| LightGBM | 0.7939 | 0.9858 | 69.1% |
| **CatBoost ✅** | **0.8294** | **0.9928** | **90.1%** |

## 🚦 Risk Tiering

| Band | Score Range | Response | Precision |
|---|---|---|---|
| 🔴 CRITICAL | 80–100 | Immediate freeze + investigation | ~96% |
| 🟠 HIGH | 60–80 | Priority review within 24h | High |
| 🟡 MEDIUM | 30–60 | Scheduled review within 1 week | Moderate |
| ⚪ LOW | 0–30 | Auto-cleared, no analyst action | Near-zero |


## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/Harimohan-byte/mule-account-detection.git
cd mule-account-detection

# Set up environment
pip install -r requirements.txt

# Launch notebooks
jupyter notebook notebooks/
```

**Inference (production):** the trained pipeline is exposed via a Flask REST endpoint — `POST /predict` returns a risk score, band, and SHAP explanation in under 100ms per account; a full 9,082-account batch scores in under 2 minutes.

## 🛠️ Tech Stack

`Python` · `CatBoost` · `XGBoost` · `LightGBM` · `scikit-learn` · `SHAP` · `pandas` / `NumPy` · `Flask` · `Jupyter`

## ⚠️ Limitations

- Validated on only 81 labeled mule examples — quarterly retraining recommended as new labels arrive.
- No temporal forward-validation (train-on-past/test-on-future) was possible after leakage removal.
- Features are dataset-specific; cross-bank deployment needs retraining with equivalent feature engineering.

## 🗺️ Roadmap

- [ ] Real-time NEFT/RTGS/IMPS/UPI feed ingestion for rolling behavioral features
- [ ] Graph-based features (counterparty network centrality)
- [ ] CUSUM change-point detection for behavioral regime shifts
- [ ] Integration with RBI fraud alerts & CERT-In threat intelligence

## 👥 Team & Acknowledgments

Developed for the **PSB Cybersecurity, Fraud & AI Hackathon 2026**, sponsored by Bank of India, IIT Hyderabad, the Department of Financial Services (Ministry of Finance), and IBA.

## 📄 License

Distributed under the MIT License — see [`LICENSE`](LICENSE) for details.

---

<div align="center">
<sub>Built with ❤️ for safer digital banking in India.</sub>
</div>
