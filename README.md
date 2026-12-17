# Applied AI Coursework 1 — Education (Student Dropout Prediction)

University coursework for **6COSC020W Applied AI**: predicting whether students **drop out**, remain **enrolled**, or **graduate**, using a **PyTorch neural network** compared with **logistic regression** and **random forest** on the UCI student success dataset.

**Author:** Kahatuduwage Disandu Anuk Perera  
**Student number:** W2052093  
**Module:** Applied AI (Education domain)

---

## Research question

> How accurately can a neural network identify students at risk of dropping out using only **first-semester** data, and does it outperform logistic regression and random forests?

| Hypothesis | Summary |
|------------|---------|
| **H1** | First-semester-only NN achieves higher **macro-F1** than logistic regression. |
| **H2** | First-semester-only NN achieves higher **Dropout recall** than random forest. |
| **H3** | First-semester features give **lower but still useful** performance vs all features. |

Results are reported honestly in the notebook (Part D); re-run cells for your environment if needed.

---

## Dataset

- **Source:** [UCI ML Repository — Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) (`ucimlrepo` id **697**)
- **Origin:** Realinho et al., Polytechnic Institute of Portalegre
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Scale:** ~4,424 students, ~36 features, target classes **Dropout / Enrolled / Graduate**

The coursework notebook **embeds** the data (gzip + base64) so it runs **offline** with no separate CSV and no download at runtime.

---

## Repository contents

| File | Description |
|------|-------------|
| `Cw1_W2052093_Kahatuduwage_Disandu_Anuk_Perera.ipynb` | Full submission notebook — Parts A–E (literature, technique comparison, implementation, evaluation, EDI & sustainability) |
| `Presentation_Script_W2052093.md` | Optional video / live-demo script |
| `README.md` | This file |

**Official university submission** is typically the single `.ipynb` only; this repo is for backup, version control, and demo prep.

---

## How to run

### Google Colab (recommended for a clean run)

1. Upload `Cw1_W2052093_Kahatuduwage_Disandu_Anuk_Perera.ipynb` to [Google Colab](https://colab.research.google.com/).
2. **Runtime → Restart session**, then **Runtime → Run all**.
3. Keep `RELOAD_FROM_UCI = False` (embedded data).

### Local (Jupyter / VS Code / Cursor)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install torch scikit-learn pandas matplotlib seaborn
```

Open the notebook, select the `.venv` interpreter, then **Restart kernel → Run all**. First cell may `pip install` missing packages if imports fail.

**Runtime:** CPU, roughly a few minutes end-to-end with fixed random seed (`SEED = 42`).

---

## Implementation overview

```text
Embedded UCI data → EDA → preprocessing (OHE + scaling on train only)
  → stratified 70/15/15 split
  → feature sets: first_semester (early warning) vs all_features
  → PyTorch MLP (3 configs) + logistic regression + random forest
  → metrics, CV, subgroup EDI analysis, sustainability (timing / CodeCarbon)
```

- **Main model:** Multilayer perceptron in **PyTorch** (ReLU, dropout, class-weighted cross-entropy, Adam, early stopping).
- **Baselines:** `sklearn` logistic regression and random forest on identical splits.
- **Demo:** `predict_student(record)` prints class probabilities for one student row.

---

## Tooling and disclosure

Development used **Cursor** with **Composer 2.5 Fast** for drafting and debugging code and text. Sources and metrics should be verified against executed notebook outputs before submission.

---

## Licence and academic use

- **Coursework:** © student work for assessment; do not present as your own without attribution.
- **Dataset:** use and cite per **CC BY 4.0** and the UCI / Realinho citation in the notebook references.

---

## Links

- **GitHub:** [BinaryVortex/Applied-AI-CourseWork-Education](https://github.com/BinaryVortex/Applied-AI-CourseWork-Education)