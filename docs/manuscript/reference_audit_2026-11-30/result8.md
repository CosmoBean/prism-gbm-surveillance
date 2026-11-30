# Reference audit, group 8

Sources used: Crossref API record for every DOI; Europe PMC full text (Booth PMC8842649, Park PMC6954557); Europe PMC abstract (Wen PMC10860967; full text XML not returned); nature.com full text (Taylor); arXiv HTML v2 full text (Ferreira 2411.04632); PMLR page and PDF (Heras Rivera). Le Cessie and Roy are checked on metadata only, because only their names and methods are cited.

---

## booth2022

**Link/metadata: OK.** Crossref for 10.3389/fonc.2022.799662 gives "Imaging Biomarkers of Glioblastoma Treatment Response: A Systematic Review and Meta-Analysis of Recent Machine Learning Studies", Front. Oncol. 12, article 799662, published online 2022-01-31. The authors are Booth TC, Grzeda M, Chelliah A, Roman A, ... (16 in all), so the first three and their order match. `pages = {799662}` is the article number, which is acceptable.

**Sentence 1 (Intro, l.64):** "Machine learning models for this decision are mostly built on the image alone and tested only within the cohort they were developed on." **SUPPORTED.**
- "Most studies only analyzed imaging features alone (15/18, 83%) whereas the remainder incorporated additional non-imaging features."
- "A third of studies did not have hold-out test sets (6/18, 33%)" and "six studies did use external hold-out tests". So 12/18 had no external test.
- Scope note: the review covers adult glioblastoma ML studies published 09/2018 to 01/2021. This matches "this decision" (progression versus mimics).

**Sentence 2 (Intro, l.66):** "Studies of treatment response have small samples and a high risk of bias." **SUPPORTED.** Abstract: "Small patient numbers, high bias risk, applicability concerns ... allow limited conclusions from studies."

**Sentence 3 (Discussion, l.953-955):** "Most models in this field are built on the image alone and tested only within the cohort they were developed on \citep{booth2022}. On the grade 4 patients of that study's held-out set, ..." The first sentence is **SUPPORTED** (same evidence as sentence 1). **Placement/clarity problem:** "that study's held-out set" comes straight after the Booth citation, so a reader will take it to mean Booth et al. In fact it refers to the Christodoulou cohort or model, which is a review-level mismatch: Booth has no held-out set of its own and no "radiomics model ... 0.80".

**Citation form:** \citep is correct throughout.

**Proposed fix:** in the Discussion, change "that study's held-out set" to "the held-out set of \citet{christodoulou2026}" (or "Christodoulou et al.'s held-out set"). Alternatively, move the Booth sentence so that it does not sit between the Christodoulou sentences and this one.

---

## ferreira2024

**Link/metadata: OK, one minor date point.** Crossref for 10.1007/978-3-032-31709-4_36 gives "Improved Multi-task Brain Tumour Segmentation with Synthetic Data Augmentation", LNCS, in *Traumatic Brain Injuries, Medical Image De-identification, and Brain Tumor Segmentation*, pp. 378-388, Springer Nature Switzerland. The authors are Ferreira, Jesus, Puladi, Kleesiek, Alves, Egger, in that order, which matches. The book editors are Baid, Bakas, et al. and are absent from the BibTeX, which is optional. Dates: published-online 2026-02-02, but the issued/print year is **2027**. The BibTeX gives 2026 with the note "Published online 2026", which is defensible. If the journal style cites the volume year, the year should be 2027. The arXiv ID 2411.04632 is the same work. The key name "ferreira2024" is only cosmetic.

**Sentence 1 (Contributions):** "segments the tumour on each scan with the top-ranked model of the BraTS 2024 post-treatment challenge \citep{ferreira2024}, used without fine-tuning". **SUPPORTED.** arXiv abstract: "This paper presents the winning solution of task 1 ... of the BraTS challenge", and the paper's Task 1 is "Adult Glioma Post Treatment". "Without fine-tuning" is a claim about PRISM, not about the source.

**Sentence 2 (Figure caption):** "The first-place BraTS 2024 post-treatment ensemble of six models, each trained with five-fold cross-validation". **SUPPORTED.**
- The Results list six Task 1 models: nnUNet, Swin UNETR and MedNeXt, each "trained only with the real dataset" or "trained with both real and synthetic data".
- "it was determined that the ensemble of all models would have the greatest potential for the test phase."
- Sec. 2.4: "each model was trained with a 5-fold cross-validation resampling method, the ensemble was then averaged together".

**Sentence 3 (Methods):** "PRISM segments each scan with the winning model \citep{ferreira2024} of the BraTS 2024 challenge for adult glioma after treatment". **SUPPORTED** (same evidence).

**Citation form:** \citep is correct and placed on the right noun phrase.

**Proposed fix:** none required. Optionally make the year match the Springer issued year (2027), or keep 2026 because it is the online-first date.

---

## herasrivera2026

**Link/metadata: OK.** The PMLR page proceedings.mlr.press/v315/heras-rivera26a.html gives "BTReport: A Framework for Brain Tumor Radiology Report Generation with Clinically Relevant Features" by Heras Rivera, Chen, Ren, Low, Ruzevick, Ben Abacha, Santamaria-Pang, Kurt, in that order, which matches. It appeared in Proc. 9th Int. Conf. on Medical Imaging with Deep Learning, PMLR vol. 315, pp. 1445-1472, 2026. Everything matches.

**Sentence 1:** "A third uses one to write reports before surgery from extracted image features and demographics." **SUPPORTED.**
- The HuskyBrain cohort is "pre-operative mpMRI studies paired with radiologist-authored reports".
- Figure 1: "variables are deterministically extracted for each case, including demographics, VASARI features, and 3D midline shift measurements. These features are utilized by context-guided LLMs".

**Sentence 2:** "Language models now draft radiology reports from automated segmentations and measurements of brain tumours \citep{valerio2025,herasrivera2026}". **SUPPORTED** for Heras Rivera. Its segmentations come from DeepMedic and from the BraTS 2023-winning ensemble, and the paper says it "constructs natural language radiology reports using reliably extracted quantitative imaging features".

**Sentence 3:** "This division of work is also used to write brain tumour reports from extracted image features and demographics." **SUPPORTED.** "BTReport performs deterministic feature extraction ... then uses large language models only for syntactic structuring and narrative synthesis."

**Sentence 4 (Table, systems):** the row reads Report before surgery / Written report Yes / Checked report No / Local Yes. **SUPPORTED.**
- Local: "To avoid cloud sharing of medical data, only local offline models were used" (gpt-oss:120b, Llama 3.1 70B).
- Checked report: No. Reports are scored against reference reports (BLEU/ROUGE/TBFact), and a radiologist review platform (BTReview) is proposed, but the pipeline does not check each generated report itself. "No" is a fair reading.

**Citation form:** \citep in prose and \citet as the table row label are both correct.

**Proposed fix:** none.

---

## lecessie1992

**Link/metadata: OK.** Crossref for 10.2307/2347628 gives "Ridge Estimators in Logistic Regression", Applied Statistics 41(1), first page 191, 1992. The authors are le Cessie S, van Houwelingen JC. Crossref lists only the first page; the standard range 191-201 is correct.

**Sentences 1-2:** "Three ridge logistic regressions \citep{lecessie1992} score each scan ..." and "... are ridge logistic regressions \citep{lecessie1992}". **SUPPORTED**, because the paper is the method source for ridge-penalised logistic regression. The current code (`prism/analyses/*`) uses sklearn `LogisticRegression` with the default or explicit `penalty="l2"`, which is ridge, so the text matches the code.

**Citation form:** \citep is correct.

**Proposed fix:** none.

---

## park2020

**Link/metadata: OK.** Crossref for 10.1186/s12885-019-6504-5 gives "A systematic review reporting quality of radiomics research in neuro-oncology: toward clinical utility and quality improvement using high-dimensional imaging features", BMC Cancer 20(1), article 29, 2020. The authors are Park JE, Kim HS, Kim D, Park SY, ... (7 in all), which matches.

**Sentence:** "Of 51 radiomics studies in neuro-oncology, nine in ten of them on glioma, 29\% were validated externally." **SUPPORTED.**
- "From 189 articles, 51 original research articles ... were selected."
- Table 1: "Study inclusion Gliomas 46 (90.1) ... Other tumors 5 (9.8)".
- "External validation Yes 15 (29.4) No 36 (70.6)"; abstract: "Only 29.4% performed external validation."

**Citation form:** \citep is correct.

**Proposed fix:** none.

---

## roy2023

**Link/metadata: OK.** Crossref for 10.1007/978-3-031-43901-8_39 gives "MedNeXt: Transformer-Driven Scaling of ConvNets for Medical Image Segmentation", LNCS, MICCAI 2023, pp. 405-415, Springer, 2023. The authors are Roy, Koehler, Ulrich, Baumgartner, Petersen, Isensee, Jäger, Maier-Hein, which matches. The LNCS volume number is not in the BibTeX; this is optional.

**Sentence:** "This model is an ensemble of nnU-Net, MedNeXt \citep{roy2023} and Swin UNETR networks ...". **SUPPORTED.** The architecture is named correctly, and the Ferreira full text confirms the ensemble uses MedNeXt (the L size with 5x5x5 kernel), nnUNet 3D full resolution and Swin UNETR.

**Citation form:** \citep is correct and placed on the architecture name.

**Proposed fix:** none.

---

## taylor2022

**Link/metadata: OK.** Crossref for 10.1038/s41598-022-16726-x gives "Discriminators of pseudoprogression and true progression in high-grade gliomas: A systematic review and meta-analysis", Sci Rep 12(1), article 13258, 2022-08-02. The authors are Taylor C, Ekert JO, Sefcikova V, Fersht N, Samandouras G, which matches.

**Sentence 1:** "In a review of 30 studies of 1,372 patients, 13 at high risk of bias, diffusion and perfusion MRI reached pooled AUCs of 0.90--0.93 in the 25 that could be pooled." **SUPPORTED.**
- "Thirty studies assessing seven distinct neuroimaging methods in 1372 patients were included."
- "Thirteen of the included 30 studies were determined to have a high risk of bias."
- "Three distinct methods across 25 studies reported sufficient data to include in a separate set of subgroup analyses: DSC-MRI (n = 12), DCE-MRI (n = 4), and DWI (n = 12)."
- "DWI (AUC = 0.93 [0.91-0.95]) and DSC-MRI (AUC = 0.93 [0.90-0.95]), compared to DCE-MRI (AUC = 0.90 [0.87-0.93])."
- Scope note: the population is high-grade glioma. The sentence's context (pseudoprogression) is compatible.

**Sentence 2:** "No cohort included perfusion or diffusion imaging, which help separate progression from treatment effects in other studies." **SUPPORTED.** "Both DWI and DSC-MRI performed with high sensitivity and specificity for differentiating PsP from TTP."

**Citation form:** \citep is correct.

**Proposed fix:** none.

---

## wen2023

**Link/metadata: OK.** Crossref for 10.1200/JCO.23.01059 gives "RANO 2.0: Update to the Response Assessment in Neuro-Oncology Criteria for High- and Low-Grade Gliomas in Adults", J Clin Oncol 41(33):5187-5199, 2023-11-20. The authors are Wen PY, van den Bent M, Youssef G, ... (24 in all), which matches.

**Sentence:** "The RANO 2.0 criteria ask for a repeat scan or histology before progression is called within 12 weeks of radiotherapy." **SUPPORTED.** Abstract: "Since the incidence of pseudoprogression is high in the 12 weeks after radiotherapy, continuation of treatment and confirmation of progression during this period with a repeat MRI, or histopathologic evidence of unequivocal recurrent tumor, are required to define tumor progression." The full text was not retrieved, but the abstract covers the claim fully.

**Citation form:** \citep is correct. The next sentence ("Advanced MRI helps in some studies but has not solved the problem.") is an uncited topic sentence. It opens the next paragraph in main.tex, and the Taylor/Kim/Leone sentences that follow support it.

**Proposed fix:** none.
