# Video / presentation script — Coursework 1 (Education)

**Student:** Kahatuduwage Disandu Anuk Perera  
**Student number:** W2052093  
**Notebook:** `Cw1_W2052093_Kahatuduwage_Disandu_Anuk_Perera.ipynb`

Adjust total length to your module requirement (this draft is ~10 minutes at a calm pace).

---

## On-screen setup

- **Face cam:** optional for intro/outro; rest is screen share of the notebook.
- **Before recording:** Restart kernel → Run all (or record immediately after a clean run).
- **Must show:** embedded data load (4,424 rows), Part C diagram, train/val/test split, three NN configs, re-run `predict_student`.
- **Must say:** research question answer; H1 supported / H2 not supported / H3 supported (with numbers from your executed Part D cell).

---

## 0:00–0:45 — Introduction

**[Show: Section 0 — title, name, student number]**

> Hello, I’m Disandu Kahatuduwage, student number W2052093. This is my Applied AI Coursework 1 on **education**.
>
> The **goal** is to identify **at-risk students** by predicting whether someone will **drop out**, stay **enrolled**, or **graduate**, using the UCI *Predict Students’ Dropout and Academic Success* dataset—about **four thousand four hundred twenty-four** students from a Portuguese polytechnic, licensed **CC BY 4.0**.
>
> My **research question** is: *How accurately can a neural network identify students at risk of dropping out using only **first-semester** data, and does it outperform logistic regression and random forests?*
>
> I state up front that I used **Cursor with Composer 2.5 Fast** to help draft and debug code and text; I verified the sources and all numbers against this executed notebook.

---

## 0:45–2:00 — Part A (application area)

**[Scroll Part A; pause on one literature figure if cited]**

> Part A reviews how AI is used in education: **learning analytics**, early warning systems, intelligent tutoring, and dropout prediction.
>
> Common techniques include **logistic regression** as a transparent baseline, **tree ensembles** for tabular data, and increasingly **neural networks** when interactions between grades, finance, and attendance matter.
>
> Challenges include **imbalanced classes**, **bias** across groups, **privacy**, and making sure predictions trigger **support**, not punishment.
>
> The **gap** this project fills is **early warning**: models that use only **first-semester** information, so advisers can act after one grading period—not after it’s too late.

---

## 2:00–3:15 — Part B (three techniques)

**[Show: comparison table + MLP justification paragraph]**

> Part B compares three techniques on this problem.
>
> **Logistic regression** is fast, interpretable, and outputs probabilities—good for policy and ethics discussions.
>
> **Random forest** is strong on tabular data and gives feature importance, but it’s my **comparison** model, not the module’s core taught implementation.
>
> **Neural networks** can learn non-linear patterns; I implement the MLP in **PyTorch** because the module requires a neural network and my hypotheses explicitly compare it to the baselines.
>
> I chose the neural network as the **main implementation**, with logistic regression and random forest on the **same splits** for a fair test.

---

## 3:15–6:30 — Part C (implementation + live demo) — core

### 3:15 — Data (offline)

**[Show: first code cell output — row/column counts and class counts]**

> All data is **embedded** in the notebook: gzip and base64, decoded with the standard library—so it runs **without internet** and without a separate CSV. `RELOAD_FROM_UCI` stays **false** for submission.
>
> We have **four thousand four hundred twenty-four** rows and three classes: roughly **two thousand two hundred** graduates, **fourteen hundred** dropouts, and **seven hundred ninety-four** still enrolled—so the task is **imbalanced**.

### 3:45 — Diagram and preprocessing

**[Show: Part C data-flow diagram; preprocessing markdown + split printout]**

> The pipeline is: raw records → cleaning → **one-hot** categoricals → **standard scaling** fitted **only on training data** → stratified **seventy / fifteen / fifteen** train, validation, and test split → models → evaluation.
>
> I define two feature sets: **first-semester only**—about **thirty** raw columns—everything except second-semester grades, because second semester would **leak future information** for early warning; and **all features** as an upper bound for hypothesis three.
>
> Class imbalance is handled with **class weights** in the neural network loss and balanced settings where appropriate for sklearn models.

### 4:30 — Neural network

**[Show: architecture description + training curves + config table]**

> The neural network is a **multilayer perceptron**: hidden layers with **ReLU**, **dropout**, **cross-entropy** with class weights, **Adam**, and **early stopping** on the validation set.
>
> I trained **three configurations**—small, deep with class weights, and wide—and picked the best on **validation macro-F1**. The winner on the early-warning task is **NN B_deep_weighted**.

### 5:15 — Live demo: `predict_student`

**[Scroll to `predict_student` cell; re-run for live demo if required]**

> For the live demo, this function takes one student’s row, applies the same encoding and scaling as training, and prints **class probabilities**.
>
> For the demo student, the model outputs about **eighty-five percent** graduate, **five percent** dropout, and **ten percent** enrolled—illustrating how advisers could see a risk profile, not only a single label. In production you’d tune the **threshold** on dropout recall, not headline accuracy.

### 6:00 — Baselines

**[Show: results table in Part C if visible]**

> On the **same test split**, logistic regression and random forest use identical preprocessing. That keeps the comparison honest.

---

## 6:30–8:30 — Part D (testing, evaluation, hypotheses)

**[Show: benchmark table, results table, “Answering the research question” output]**

> Part D holds out the test set until the end. I report **macro-F1** for overall balance across classes and **dropout recall**—the metric that matters for catching at-risk students.
>
> On **first-semester-only** features, test results are:
>
> - Logistic regression: **macro-F1 0.692**, dropout recall **0.734**
> - Random forest: **macro-F1 0.615**, dropout recall **0.771**
> - Neural network **B_deep_weighted**: **macro-F1 0.698**, dropout recall **0.701**
>
> I also compare to a **Martins et al.** literature benchmark around **seventy-nine percent accuracy**—our accuracies are in a similar ballpark, though metrics and feature timing differ, so that’s indicative not identical.
>
> **Hypotheses:**
>
> - **H1**—neural network beats logistic regression on macro-F1: **supported**—0.698 versus 0.692, a small but real margin.
> - **H2**—neural network beats random forest on dropout recall: **not supported**—0.701 versus 0.771; the forest catches more dropouts in this setup.
> - **H3**—first semester is worse than all features but still useful: **supported**—first-semester macro-F1 **0.698** versus **0.744** with all features.
>
> So the honest answer to the research question: the neural network is **slightly best on macro-F1** among the three, but **does not beat random forest on dropout recall**; early-semester-only data **works**, but **full history helps**.
>
> I include **unit tests**—no train-test overlap, scaler fit on train only, no second-semester columns in the early feature set—and **error analysis** on costly mistakes like predicting graduate when the student actually dropped out.

**Note:** If you re-run the notebook, update the spoken numbers in this section to match the Part D output cell.

---

## 8:30–9:30 — Part E (EDI and sustainability)

**[Show: subgroup metrics table; sustainability summary]**

> Part E covers **equity** and **environment**.
>
> For EDI, I break down **dropout recall** and false-positive rates across groups like gender, age, scholarship, and international status. The data come from **one institution**, so generalisation and historical bias are limitations—models should support human advisers, with **consent** and **GDPR** in mind, and avoid labelling students in ways that become self-fulfilling.
>
> For sustainability, I measure **training time** and energy—using **CodeCarbon** where it runs—with a fallback estimate. Logistic regression is cheapest; the neural network costs more per retrain, so in production I’d favour **lightweight scoring**, **retrain once per semester**, and efficient batch jobs—not real-time heavy GPU training for every student.

---

## 9:30–10:00 — Closing

**[Show: Section 0 hypotheses or References]**

> To summarise: I built a **reproducible, offline** pipeline with embedded UCI data, implemented a **PyTorch MLP** with two fair baselines, and evaluated **early-warning** versus **all-features** settings. The neural network **marginally wins on macro-F1**, but **random forest wins on dropout recall** here—so for a real early-alert system I’d consider **ensembling** or optimising thresholds for recall, always paired with human support.
>
> Thank you—I’m happy to take questions on the code or results.

---

## ~5 minute cut-down

- Part A and B: **30 seconds** each.
- Part C + live `predict_student`: **3 minutes**.
- Part D (numbers + hypotheses): **1.5 minutes**.
- Part E + close: **30 seconds**.

---

## Likely viva / Q&A

| Question | Short answer |
|----------|----------------|
| Why first semester only? | Simulates what you know **early**; second semester leaks the future. |
| Why macro-F1 and dropout recall? | Imbalanced three-class problem; missing dropouts is costly. |
| Why did H2 fail? | Random forest + class weighting captured dropout patterns better on this split; NN B_deep was tuned for macro-F1 on validation. |
| Explain the MLP in one sentence. | Numeric + one-hot features → hidden ReLU layers → softmax over three classes. |
| Where is data leakage prevented? | Scaler/ohe **fit on train**; test untouched; assert no 2nd-sem columns in early set. |
| Would you deploy the NN? | Maybe not alone—weigh **recall** and **fairness** across subgroups; LR or RF might be better for pure dropout catching. |