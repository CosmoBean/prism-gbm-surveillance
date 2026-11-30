# Reference audit, group 3

Sources used: Crossref API for every DOI; PubMed (Stupp 15758009, Varoquaux 28655633); PMC8637231 (Arun); Springer chapter pages (Johansson, Mehrtens); arXiv HTML 2506.18162 (Mehrtens); Semantic Scholar abstract (Prucker, Mehrtens); a git clone of the GitHub repo (christodoulou2026code).

---

## arun2021
**Link/metadata: OK.** Crossref 10.1148/ryai.2021200267 gives "Assessing the Trustworthiness of Saliency Maps for Localizing Abnormalities in Medical Imaging", Radiology: Artificial Intelligence 3(6) e200267, Nov 2021. The 13 authors are in the same order (Arun ... Kalpathy-Cramer).

**Sentence:** "In chest radiographs, saliency maps drawn after the fact localise abnormalities poorly \citep{arun2021,saporta2022} and can be insensitive to the model's own weights \citep{arun2021}."
- The modality is correct. The study used chest radiographs only: the SIIM-ACR Pneumothorax set (10,675 images) and the RSNA Pneumonia set (14,863 images).
- "Localise poorly" is SUPPORTED. The abstract says all eight saliency methods failed at least one trustworthiness criterion and localised worse than localization networks.
- "Can be insensitive to the model's weights" is SUPPORTED. The paper says: "Five and two saliency methods (of eight) failed the model randomization test on the segmentation and detection datasets, respectively, suggesting that these methods are not sensitive to changes in model parameters". It also says XRAI showed "invariance to the trained model parameters". The hedge "can be" fits, because several other methods (GCAM, GBP, GRAD, SG, SIG) did depend on the weights.

**Citation form: OK.** Both are \citep, and each sits on the clause it supports.
**Fix:** none.

---

## christodoulou2026code
**Link/metadata: OK, with one note.** The URL resolves. Commit 643c888 exists and is the current HEAD ("Create AUTHORS.md", Georgios Vamvouras, 9 Jan 2026). AUTHORS.md names Georgios Vamvouras as the sole author of the code, so "Vamvouras, G." and the year 2026 are correct. The README title is "Radiomics-based Progression Classification on MU-Glioma-Post", which matches the first part of the BibTeX title.
- Note: the repository slug says "...MGMT-methylation-prediction-in-high-grade-glioma", but the repository content is progression classification. The BibTeX title follows the README, which is the right choice. Nothing to change.

**Sentence 1:** "...evaluated on a single held-out set of 30 patients (AUC 0.80) \citep{christodoulou2026,christodoulou2026code}."
- 30 patients: SUPPORTED by the code. From `bin_class/256_features/rank.log`: "[split] Patients total: 203 | train-cv: 173 | test: 30" and "Rows total: 593 | train-cv: 497 | test: 96". In `rank_and_split__4.py`: `N_TEST_PATIENTS = 30`.
- AUC 0.80: SUPPORTED by the code for the LightGBM model with 256 features. From `256_features/lgbm.log`: "[test] ROC AUC: 0.7995". The other classifiers on the same split score lower: logreg 0.6928 and SVC 0.6503. The 0.80 therefore matches the LightGBM run. Whether that is the model the paper reports should be confirmed against the christodoulou2026 article, which belongs to another audit group.

**Sentence 2:** "...scored its model on one held-out set of 30 patients" is SUPPORTED (same evidence).

**Sentence 3 (Table, models):** "256 of 4,892 radiomic features of the current scan, selected within training (the authors' code \citep{christodoulou2026code})"
- 4,892 is SUPPORTED. From rank.log: "Features used (train-cv): 4892". (`corr_stats__4c.csv` lists 4,895 "All features", a different count from a different step; the 4,892 in the selection log is the relevant one.)
- 256 is SUPPORTED. The log says "feature_list__4.csv (256 features)". All 256 are `core__...` current-scan features, with no delta or previous-scan features, so "of the current scan" holds.
- "Selected within training" is SUPPORTED. The importance ranking is computed on train-cv only ("# importance (train-cv only)"; `compute_importance_traincv`).
- **Citation form problem:** a \citep inside an existing parenthesis renders as "(the authors' code (Vamvouras 2026))", with nested parentheses. Use `\citealp{christodoulou2026code}` to get "(the authors' code Vamvouras 2026)", or rephrase as "selected within training, as in the authors' code \citep{christodoulou2026code}".

**Sentence 4:** "We ran the radiomics model published on MU-Glioma-Post \citep{christodoulou2026} with its authors' public code \citep{christodoulou2026code} and settings..." The code citation is SUPPORTED: it is public code containing the full pipeline. The form is OK.

**Fix:** remove the nested parentheses in the Table row (see above). Otherwise none.

---

## geirhos2020
**Link/metadata: OK.** Nature Machine Intelligence 2(11):665–673, 2020. The seven authors are in the same order.

**Sentence:** "Models learn shortcuts: signals that predict the label but are not what the reader cares about." SUPPORTED. Geirhos defines shortcuts as decision rules that perform well on standard benchmarks but are not the intended solution and fail to transfer. The paraphrase is fair.

**Citation form: OK.**
**Fix:** none.

---

## johansson2015
**Link/metadata: OK.** Crossref and Springer give "Handling Small Calibration Sets in Mondrian Inductive Conformal Regressors", SLDS 2015, pp. 271–280. Springer lists it as "Lecture Notes in Computer Science (LNAI), volume 9047". LNAI is an LNCS subseries, so "LNCS 9047" is acceptable. The six authors are in the same order.

**Sentence:** "Small calibration groups make the thresholds conservative." SUPPORTED. The abstract says calibration sets "must contain an adequate number of instances to support the chosen confidence level. This problem is particularly prevalent when using Mondrian inductive conformal prediction". When the significance level falls between calibration instances, the standard procedure is to "choose the more nonconforming one, thus guaranteeing validity, but producing conservative conformal predictors".
- Scope note (minor): the paper is about conformal regressors, but the mechanism (rounding to the more nonconforming calibration score) is general. Not an error.

**Citation form: OK.**
**Fix:** none.

---

## mehrtens2023
**Link/metadata: two small issues.** The DOI resolves to the right chapter, pp. 198–207, 2023 (Springer; arXiv 2506.18162).
- (a) The **volume is missing**. Springer gives LNCS **volume 14291**. Add `volume = {14291}`.
- (b) The second author is printed as "**Tabea Bucher**" by both Springer and Crossref (Semantic Scholar has "Tabea-Clara Bucher"). The BibTeX has "Bucher, Tabea-Clara". To match the publisher record exactly, use `Bucher, Tabea`. This is optional, but your citation-congruence rule favours the publisher record.

**Sentence 1:** "The 80% holds on average over scans when new patients are exchangeable with the calibration patients ... \citep{romano2020,barber2021limits,mehrtens2023}." SUPPORTED. The paper says: "The core assumption of conformal predictions is the exchangeability of calibration and test data sets", and "provides a predictive set that covers the correct class with 90% probability on average". The gloss "swapping them would not change the joint distribution" is not stated by Mehrtens, but the co-cited romano2020 and barber2021limits cover it.

**Sentence 2:** "The guarantee holds on average, not within each subgroup \citep{barber2021limits,mehrtens2023}, and it is not guaranteed under distribution shift \citep{mehrtens2023}." SUPPORTED:
- "it does not guarantee this for individual instances or structured subgroups of the data"
- "not reliable for subsets of the data, such as individual classes or patient attributes" (abstract)
- "Conformal predictions guarantees do not hold under distributional-shift of the input variable or the label distribution"

**Sentence 3:** "...the guarantee holds on average over scans rather than within each group" is SUPPORTED (same passages).

**Citation form: OK.**
**Fix:** add `volume = {14291}`. Optionally change the author to `Bucher, Tabea`.

---

## prucker2025
**Link/metadata: OK.** Radiology 317(2) e251844, Nov 2025. The 17 authors are in the same order.

**Sentence:** "Of oncology CT reports simplified by an open-weight model, 6% contained factual errors." SUPPORTED.
- Abstract: "LLM-simplified versions created using Llama 3.3 70B (Meta) with mandatory radiologist review". Llama 3.3 is open-weight.
- Abstract: "Radiologist review revealed factual errors in 6% (moderate, 2%; severe, 4%) ... of simplified reports".
- Optional precision: the errors were found on radiologist review, before any correction. The sentence does not claim otherwise.

**Citation form: OK.**
**Fix:** none.

---

## stupp2005
**Link/metadata: OK.** NEJM 352(10):987–996, 10 Mar 2005. The authors are Stupp, Mason, van den Bent, and others (19 in all, in that order).

**Sentence 1:** "At UCSF-ALPTDG it marks scans 42 to 125 days after the start of radiotherapy, which assumes the standard six-week course." SUPPORTED. The abstract describes "daily fractions of 2 Gy given 5 days per week for 6 weeks, for a total of 60 Gy". Six weeks is 42 days, and 42 + 84 days (12 weeks) = 126. The upper bound of 125 is the authors' own operational choice, not a claim from the source.

**Sentence 2:** "Even with surgery, radiotherapy and temozolomide, median survival is about 15 months." PARTLY, on scope only. The number is correct: "the median survival was 14.6 months with radiotherapy plus temozolomide". However, Stupp studied glioblastoma only (and 84% of patients had debulking surgery). In the manuscript, the sentence follows one about gliomas in general and glioblastoma in particular, so its subject is implicit. A reader could take it to mean all gliomas.
- Proposed wording: "In glioblastoma, even with surgery, radiotherapy and temozolomide, median survival is about 15 months \citep{stupp2005}."

**Citation form: OK.**
**Fix:** make the glioblastoma subject explicit in the Introduction sentence. Check LOCKED.md first in case the sentence is locked.

---

## varoquaux2018
**Link/metadata: OK.** NeuroImage 180 (Pt A):68–77, Oct 2018 (online 24 Jun 2017). Sole author Gaël Varoquaux. The year 2018 matches the print issue.

**Sentence:** "...averaged over the five repeats, because a single split of a small cohort gives an estimate with a wide error \citep{an2021,varoquaux2018}." SUPPORTED. The abstract says "sample sizes of many neuroimaging studies inherently lead to large error bars, eg ±10% for 100 samples. The standard error across folds strongly underestimates them."
- Minor note, no change needed: Varoquaux's point is that error bars stay large even with cross-validation. The citation supports "a single split gives a wide error". It does not claim that repeating removes the error, and the sentence does not say that either.

**Citation form: OK.**
**Fix:** none.

---

## zech2018
**Link/metadata: OK.** PLOS Medicine 15(11) e1002683, 6 Nov 2018. The six authors are in the same order.

**Sentence:** "Models learn shortcuts..." SUPPORTED. Zech et al. showed that the pneumonia CNNs could identify the hospital system that produced a radiograph and that performance varied across sites. This is the canonical confounding/shortcut example.

**Citation form: OK.**
**Fix:** none.
