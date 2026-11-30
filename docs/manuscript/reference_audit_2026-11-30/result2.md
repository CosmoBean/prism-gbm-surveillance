# Reference audit, group 2 (result)

Audited 2026-11-30. Sources: Crossref API for every DOI; arXiv abs page and PDF (mansour2026); author PDF on cs.emory.edu and Carl Yang's publication list (pham2026); Europe PMC full-text XML of PMC13702278 (siakallis2026); arXiv 2512.16189v2 HTML (zeba2026, preprint of the ESWA article); University of Miami Esploro record (christodoulou2026 abstract); the authors' GitHub repository at commit 643c888 (christodoulou2026code). The ScienceDirect full text of christodoulou2026 returned HTTP 403 and the Elsevier API returned 429, so I could not read the article body.

---

## angelopoulos2023

**Link/metadata: OK.** Crossref 10.1561/2200000101 gives: Angelopoulos, Anastasios N.; Bates, Stephen; "Conformal Prediction: A Gentle Introduction"; Foundations and Trends in Machine Learning 16(4):494-591; 2023-03-27. Everything matches.

**Sentences**
1. "Conformal prediction turns a score into a set of possible outcomes that contains the true one at a chosen rate": SUPPORTED. The abstract says it produces "sets that are guaranteed to contain the ground truth with a user-specified probability, such as 90%".
2. "...calibrated to contain the true outcome in at least 80% of scans on average": SUPPORTED. The guarantee is marginal coverage of at least 1-alpha, which is an average over draws. "On average" is the correct hedge.
3. "80% split-conformal set": SUPPORTED. Split conformal is the method at the core of the tutorial.

**Citation form: OK.** All three uses are \citep, each placed on the conformal clause.

**Fix:** none.

---

## christodoulou2026

**Link/metadata: OK.** Crossref 10.1016/j.ejrai.2026.100074 gives: Christodoulou RC, Vamvouras G, Pitsillos R, Solomou EE, Georgiou MF (same order); "Explainable radiomics with probability calibration for postoperative glioblastoma surveillance"; European Journal of Radiology Artificial Intelligence, vol. 5, article 100074; issued 2026-03. Everything matches. The DOI resolves to PII S3050577126000058.

**Evidence available.** Abstract (Esploro record): "The LightGBM model trained on 256 radiomics features achieved an AUC of 0.80 on the held-out patient test set, with a confusion matrix indicating sixteen false positives and six false negatives." It also says "external, multi-centre validation ... warranted". The abstract does not give the size of the test set. The authors' repository at commit 643c888 has `N_TEST_PATIENTS = 30` (code/bin_class/rank_and_split__4.py line 46). Its 256_features/rank.log has "[split] Patients total: 203 | train-cv: 173 | test: 30" and "Rows ... test: 96", and its 256_features/lgbm.log has "[test] ROC AUC: 0.7995". I could not read the article full text (403), so I could not confirm whether the paper itself states "30 patients".

**Sentences**
1. "A radiomics model published on MU-Glioma-Post ..., was evaluated on a single held-out set of 30 patients (AUC 0.80) \citep{christodoulou2026,christodoulou2026code}": SUPPORTED. AUC 0.80 comes from the abstract, and 30 patients from the code log, which is cited here too.
2. "A radiomics model published on this cohort reported 0.80 on one held-out set of 30 patients \citep{christodoulou2026}": PARTLY. The 0.80 is in the abstract. The "30 patients" was verified only in the code, and the code is not cited in this sentence. "Reported" also attributes the 30 to the paper. Fix: cite `\citep{christodoulou2026,christodoulou2026code}`, as in sentence 1. Alternatively, confirm from the article PDF that the paper states 30 test patients.
3. "On the held-out set of the published radiomics study \citep{christodoulou2026}, PRISM's combined model reached an AUC of 0.85 on the set's 13 grade 4 patients (29 evaluation scans)": PARTLY. Which patients make up the held-out set is known only from the code (the patient list in rank.log). The 0.85 / 13 / 29 figures are PRISM's own results, so they are not checkable against the source. Fix: `\citep{christodoulou2026,christodoulou2026code}`.
4. "PRISM ranked follow-up scans better than the radiomics model of \citet{christodoulou2026}, previously published on the same cohort": SUPPORTED as attribution. The comparison is the manuscript's own result. The paper does use MU-Glioma-Post.
5. "The published radiomics study on MU-Glioma-Post scored its model on one held-out set of 30 patients \citep{christodoulou2026,christodoulou2026code}": SUPPORTED, on the same basis as sentence 1.
6. Table caption, "the published radiomics model on MU-Glioma-Post \citep{christodoulou2026}": SUPPORTED.
7. Table tab:systems row "Progression, radiomics, MU-Glioma-Post | Separate scores No | Calibrated probability | Basis by design No | Tested elsewhere None | ...": SUPPORTED.
   - The model is radiomics only, so there are no separate imaging and history scores.
   - Platt calibration is in the title and the abstract.
   - The explanations are post hoc SHAP-type ("Global explanations showed that the model mainly relied on coarse-scale wavelet/LoG ... textures"), so "Basis by design No" holds.
   - The abstract calls external validation "warranted", so "None" holds.
8. "We ran the radiomics model ... with its authors' public code \citep{christodoulou2026code} and settings": SUPPORTED. The repository README is titled "Radiomics-based Progression Classification on MU-Glioma-Post".

**Citation form: OK.** \citet is used where the name is the subject or a table row label, and \citep elsewhere.

**Fix:** add `christodoulou2026code` to the citations in sentences 2 and 3.

---

## gagnon2026

**Link/metadata: OK, one trivial difference.** Crossref 10.1038/s41597-025-06499-z gives: Gagnon L, Gupta D, Nguyen U, Correia de Verdier M, Saluja R, Mastorakos G, ... (20 authors); Scientific Data 13(1), article 183; published online 2026-01-06. Everything matches. The record's title ends "...annotated multimodal MRI Dataset" with a capital D, which does not matter under sentence case.

**Sentence.** "...further cohorts such as Burdenko and UCSD-PTGBM \citep{gagnon2026} to fill the small groups of scans": SUPPORTED. The abstract says UCSD-PTGBM "includes 243 timepoints on 178 subjects with histopathologically-proven glioblastoma", so it is a post-treatment glioblastoma MRI cohort that could serve this purpose.

**Citation form: OK.** \citep sits directly on UCSD-PTGBM.

**Fix:** none.

---

## jang2018

**Link/metadata: minor.** Crossref 10.1038/s41598-018-31007-2 gives: Jang B-S, Jeon SH, Kim IH, Kim IA; "Prediction of Pseudoprogression versus Progression using Machine Learning Algorithm in Glioblastoma"; Scientific Reports 8(1), article 12516; 2018-08-21. Everything matches except that the bib entry has no issue number. Crossref lists issue 1. This is optional, since Scientific Reports is usually cited without the issue.

**Sentence (table row).** "Pseudoprogression or progression | Compared only | n/r | No | 1 cohort | No": SUPPORTED.
- Task: "distinguish pseudoprogression (PsPD) from progression (PD)".
- "Compared only": Model 1 (MRI + clinical) was compared against Model 2 ("MRI data alone") and Model 3 ("clinical feature alone").
- "1 cohort": "Patients from two institutions were allocated to training (N = 59) and testing (N = 19) datasets, respectively", meaning the test set came from the second institution.

**Citation form: OK.** \citet is used as a row label.

**Fix:** none. Adding `number = {1}` is optional.

---

## mansour2026

**Link/metadata: OK.** arXiv 2610.34599 gives: "An Agentic AI Workflow for Liver Lesion Segmentation and Structured Radiology Reporting". The authors are Mansour, Fatma Ahmed; Ferdousi, Rahatara; Ashor, Zyad Medhat Mahmoud; Elshenawy, Manar Fathy; Shehaby, Ibrahim; Elmongi, Salma; Ahmed, S., in the same order as the bib. The citation date is 2026/10/25, so year 2026 matches.

**Sentences**
1. "Language models now draft radiology reports from automated segmentations and measurements of ... liver lesions \citep{mansour2026}": SUPPORTED. The abstract says "A large language model (LLM) organizes these measurements into a predefined reporting schema", and the measurements come from nnU-Net segmentation. The source works with CT, which the sentence does not contradict.
2. "...or trace them without reporting a test of the check itself \citep{mansour2026}": SUPPORTED.
   - Section III-E: "numerical consistency checking against the source measurement JSON. Values without a corresponding computational source are flagged for review. These checks establish numerical traceability..."
   - Section IV: "The reporting prototype incorporates numerical consistency checks against computed measurements. Reporting accuracy and clinical usability were not quantitatively evaluated."

**Citation form: OK.**

**Fix:** none.

---

## pham2026

**Link/metadata: OK.** The URL serves a 7-page PDF with this exact title. Its author list is Pham, Nguyen, Le KTQ, Rutledge-Jukes, Le Q, Huynh HN, Le TQ, Xu, Yadav, Yang, Sun, Huynh PK, Kpodonu, which matches the bib order. Carl Yang's publication page lists it as "Proceedings of the Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC), 2026". Crossref has no DOI for it yet.

**Sentence.** "Other checks for clinical text either forbid numeric measurements \citep{pham2026}": SUPPORTED. Section J says the constraint prompt "(ii) disallows numeric measurements or interval values", and "Measurement safety blocks measurement-like text patterns". The abstract says the verifier prevents the report "fabricating numeric measurements".

**Citation form: OK.**

**Fix:** none.

---

## siakallis2026

**Link/metadata: OK.** Crossref 10.3390/cancers18203383 gives: Siakallis L, Bisdas S; "Automated RANO 2.0-Aligned Response Assessment for Glioblastoma Clinical Trials: External Evaluation Against Expert Annotations"; Cancers 18(20):3383; 2026-10-19. Everything matches.

**Sentence (table row).** "RANO 2.0 category from masks and rules, LUMIERE | No | No | Yes | n/a | No | n/a | n/r":
- Task cell: SUPPORTED. The abstract says "automated pipeline for auditable, RANO 2.0-aligned imaging-only response assessment using pre-existing segmentation masks", run on "the public single-centre LUMIERE dataset" with "Deterministic rule-based processing".
- Per-scan uncertainty "No": SUPPORTED. The only uncertainty in the paper is the cohort-level "patient-level clustered bootstrap" for the agreement statistics. The pipeline gives no per-scan uncertainty.
- Basis by design "Yes": SUPPORTED, because the output comes from explicit rules.
- Tested elsewhere "n/a": PARTLY, a judgment call. The authors frame the work as "We externally evaluated an automated pipeline ...". The pipeline is rule-based and not trained, so "n/a" is defensible, but a reader may see it as contradicting the title's "External evaluation". Fix: either "1 cohort" (LUMIERE), or keep "n/a" and add a table note: "rule-based, no training cohort; evaluated on LUMIERE".

**Citation form: OK.** \citet is used as a row label.

**Fix:** optional clarification of the "Tested elsewhere" cell, as above.

---

## vangriethuysen2017

**Link/metadata: OK.** Crossref 10.1158/0008-5472.CAN-17-0339 gives: van Griethuysen JJM, Fedorov A, Parmar C, Hosny A, ... (10 authors); "Computational Radiomics System to Decode the Radiographic Phenotype"; Cancer Research 77(21):e104-e107; 2017. Everything matches.

**Sentence.** "It computes 4,892 radiomic features of the current scan with PyRadiomics \citep{vangriethuysen2017}, keeps the 256 best ranked within each training set...": SUPPORTED for what is attributed to the source, which is the PyRadiomics tool. The 4,892 is not a PyRadiomics number. It comes from the authors' pipeline: their 256_features/rank.log says "Features used (train-cv): 4892". The citation is placed correctly on "PyRadiomics". If you want the number sourced, `christodoulou2026code` could go on the 4,892 / 256 clause, or on the next sentence, "The authors' code labels every scan...". This is optional.

**Citation form: OK.** \citep, with `(LightGBM, \citealp{ke2017})` correct inside the parentheses.

**Fix:** none required. Citing the code for 4,892 is optional.

---

## zeba2026

**Link/metadata: OK, one note.** Crossref 10.1016/j.eswa.2026.132966 gives: "Mitigating hallucinations in healthcare LLMs with granular fact-checking and domain-specific adaptation"; Expert Systems with Applications, vol. 329, article 132966; issued 2026-11; 11 authors in the bib order. The note concerns the second author: Crossref splits the name as family "Mamun", given "Abdullah Al", while the bib has "Al Mamun, Abdullah". arXiv gives "Abdullah Al Mamun". Only the first author is printed in author-year text, so this does not matter in the text. Crossref has no abstract. I read the arXiv preprint (2512.16189v2) instead and did not compare it against the ESWA version of record.

**Sentences**
1. "One alternative tests each statement of a generated summary against the patient record \citep{zeba2026}": SUPPORTED. The fact-checking module breaks the summaries and EHRs into atomic "propositions" of the form (entity, attribute, value, time) and checks each proposition against the EHR. It is evaluated on "3,786 propositions extracted from 104 summaries". The data are MIMIC-III.
2. "Similar rule-based checks test generated text against its source record \citep{zeba2026}": SUPPORTED, with a nuance. The checks are "deterministic logical checks" ("discrete logic"), including numerical consistency, negation and temporal checks. However, the matching step uses embedding semantic similarity, so the module is not purely rule-based. It is acceptable as written. A more precise wording would be "Similar deterministic checks".

**Citation form: OK.**

**Fix:** none required. "rule-based" → "deterministic" is optional.
