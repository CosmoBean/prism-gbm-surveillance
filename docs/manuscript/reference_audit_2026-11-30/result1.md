# Reference audit, group 1

Sources used: Crossref API (all DOIs), DataCite and arXiv abs pages (MONAI, Jabal preprint), Europe PMC abstracts, NCBI efetch full text from PMC (An 2021 PMC8360533, Shi 2025 PMC12448867, Van Calster 2019 PMC6912996, Yu 2022 PMC9152694 abstract), nature.com full text (Mahmoud 2025), ACL Anthology PDF (Gabriel 2021), arXiv PDFs (Jabal 2603.21494, MONAI 2211.02701). I could not get the Pencina 2008 full text (Wiley, paywalled); the abstract came from Crossref.

---

## an2021

**Link/metadata: OK.** The DOI resolves to this work. Crossref gives "Radiomics machine learning study with a small sample size: Single random training-test set split may lead to unreliable results", An C, Park YW, Ahn SS, Han K, Kim H, Lee S-K, PLOS ONE 16(8): e0256152, 2021. Everything matches.

**Sentence 1:** "Single splits of small cohorts give unstable estimates." **SUPPORTED.** The abstract says: "machine learning after a single random training-test set split may lead to unreliable results in radiomics studies especially with small sample sizes". The introduction says random splitting "increases the errors in estimated model performance and the instability of validation results, especially with small sample sizes".

**Sentence 2:** "...averaged over the five repeats, because a single split of a small cohort gives an estimate with a wide error." **SUPPORTED.** The paper repeated 1,000 splits: "The AUCs in training and testing varied among different training-test set pairs, especially with the undersampled datasets". One example: test AUC 0.667 vs 0.911 for the same task. The source does not test 5-repeat averaging specifically. The sentence gives only the motivation, so that is fine.

**Citation form: OK.** Both citations are \citep and parenthetical, placed on the supporting clause.

**Fix:** none.

---

## cardoso2022monai

**Link/metadata: OK.** arXiv 2211.02701 and DOI 10.48550/arXiv.2211.02701 point to "MONAI: An open-source framework for deep learning in healthcare", Cardoso MJ, Li W, Brown R, Ma N, Kerfoot E, ... (57 authors), submitted 2022-11-04. The first four authors and their order match, and "others" is fine.

**Sentence:** "The comparison segmenter is the Swin UNETR [hatamizadeh2022] released in MONAI [cardoso2022monai] for BraTS 2021." **SUPPORTED** as a software citation. Table 1 of the MONAI paper ("MONAI Network Definitions") lists "SwinUNETR". The MONAI paper does not mention BraTS 2021 or the pretrained BraTS weights. That detail rests on hatamizadeh2022 (not in this group) or on the MONAI model-zoo page, so the MONAI citation is correctly placed on "released in MONAI" only.

**Citation form: OK** (\citep).

**Fix:** none.

---

## gabriel2021

**Link/metadata: OK.** The DOI resolves to "GO FIGURE: A Meta Evaluation of Factuality in Summarization", Gabriel S, Celikyilmaz A, Jha R, Choi Y, Gao J. It appeared in Findings of ACL: ACL-IJCNLP 2021, pp. 478-487. Everything matches.

**Sentence 1:** "Automatic measures of factual accuracy are not always valid, and how well they work depends on the metric and the domain." **SUPPORTED.** From Section 4: "ROUGE-(1/L) are frequently invalid as factuality metrics ... the performance of Cloze metrics varies across domains (BLANC-Tune is invalid on XSUM, but does fairly well on other domains)". From the abstract: "performance is highly dependent on the way in which questions are generated."

**Sentence 2:** "Planted errors are also used to evaluate other factuality checks." **SUPPORTED.** The framework evaluates metrics on "diagnostic factuality data" built from summaries "with injected errors" (Section 3; footnote: "we inject up to a maximum of x ... errors"). The source is about summarization. The sentence says only "other factuality checks", which is fair.

**Citation form: OK** (\citep).

**Fix:** none.

---

## jabal2026

**Link/metadata: OK.** Crossref for 10.1148/ryai.260234 gives "Agentic Automation of BT-RADS Scoring Using an End-to-End System for Standardized Glioma Follow-up Assessment". The authors are Jabal MS, Zhang J, LaBella D, Houk JL, Zhang D, Rudie JD, Mazurowski MA, Magudia K, Calabrese E, and the order matches the bib. It is in Radiology: Artificial Intelligence 8(6), article e260234, issued 2026-11-01. Everything matches.
- Minor and optional: the arXiv preprint 2603.21494 exists, but its title and author order differ. Its title is "Agentic Automation of BT-RADS Scoring: End-to-End Multi-Agent System for Standardized Brain Tumor Follow-up Assessment", and it lists Magudia before Mazurowski. The bib's note points to it without claiming the same title, so it is acceptable. You could drop the note now that the journal version is out.

**Sentence 1 (Intro):** "Another system uses a language model to extract clinical variables from notes, which rules then combine with tumour volumes to assign a BT-RADS category." **SUPPORTED.** The abstract says: "An extractor agent identified clinical variables from clinical notes using gpt-oss-20b ... A scorer agent applied BT-RADS decision logic integrating the clinical variables with quantitative volumetrics." The preprint (Section 2.3) says the scorer "implements BT-RADS decision logic through sequential rule application", so "rules" is accurate.

**Sentence 2 (Related work):** "In another recent system, a language-model agent extracts clinical variables from the notes, and rules combine them with automated tumour volumes to assign a BT-RADS category." **SUPPORTED.** The volumes are automated: "A 3D convolutional neural network implemented in nnU-Net" (preprint Section 2.2).
- Editorial point, not a citation error: sentences 1 and 2 are near-duplicates. Consider shortening one of them.

**Table row (systems table):** "BT-RADS category per examination; Separate scores No; Per-scan uncertainty n/r; Basis by design Yes; Tested elsewhere None; Written report No; Local Yes". **SUPPORTED.**
- Single centre: "509 consecutive posttreatment glioma MRI examinations ... from a single center".
- Local: "local open-weight inference preserving data privacy".
- Basis by design: each extraction has an "evidence span" and follows a rule flowchart.
- I found no per-scan probability or uncertainty output in the preprint, so n/r is right.

**Citation form: OK.** The prose uses \citep. The table uses \citet as the row label, so the author name is the cell content.

**Fix:** none required. Optionally remove the duplication between the two prose sentences.

---

## mahmoud2025

**Link/metadata: OK.** Crossref gives "MU-Glioma Post: A comprehensive dataset of automated MR multi-sequence segmentation and clinical features", Mahmoud E, Gass J, Dhemesh Y, Greaser J, ... Nada A. It is in Scientific Data 12(1), article 1847, published online 2025-11-20. Everything matches.

**Sentence 1:** "A radiomics model published on MU-Glioma-Post [mahmoud2025], the cohort used in this study, ..." **SUPPORTED.** The citation is placed on the dataset name, and the model claims go to christodoulou2026 (not in this group).

**Sentence 2:** "At MU-Glioma-Post and UCSF-ALPTDG, they mark the same four regions." **SUPPORTED (MU part).** The paper says: "Label 1, non-enhancing tumor core (NETC); Label 2, surrounding non-enhancing FLAIR hyperintensity (SNFH); Label 3, enhancing tissue (ET); and Label 4, resection cavity (RC)." I did not check the UCSF part; it belongs to fields2024 in another group.

**Sentence 3:** "PRISM is developed on MU-Glioma-Post (MU) [mahmoud2025, yaseen2025tcia]..." **SUPPORTED.** This is a dataset citation.

**Sentence 4:** "The data were collected under the approvals of the original studies [mahmoud2025, ...] and contain no identifiers..." **SUPPORTED (MU part).** The Methods say: "approved by the University of Missouri Institutional Review Board (IRB #2096253 MU). The IRB granted a waiver of informed consent for the retrospective collection and sharing of de-identified patient data".

**Table 1 cell:** "Automatic masks refined by neuroradiologists [mahmoud2025]". **SUPPORTED.** The paper says: "segmented using ... FeTS, and ... FL-PoST toolbox ... Each segmentation was then manually refined by University of Missouri neuroradiologists". The other MU cells in the table (counts, IQRs) are the author's own derived values and are not attributed to the citation.

**Citation form: OK** (\citep throughout).

**Fix:** none.

---

## pencina2008

**Link/metadata: OK.** Crossref gives "Evaluating the added predictive ability of a new marker: From area under the ROC curve to reclassification and beyond", Pencina MJ, D'Agostino RB Sr, D'Agostino RB Jr, Vasan RS. It is in Statistics in Medicine 27(2):157-172, print issue 2008-01-30 (online 2007-06-13). 2008 is the correct citation year.

**Sentence:** "The useful measure is what a model adds beyond what a clinician already knows [pencina2008, beaulieujones2021]." **PARTLY (minor).** I checked the abstract only, because the full text is paywalled. Pencina is about "the improvement in risk prediction offered by these new models" when a new biomarker is added to an existing multivariable model (Framingham risk factors). It proposes NRI and IDI "in addition to the AUC". It supports "what a new marker adds beyond an existing model or standard information". It does not speak of "what a clinician already knows"; that framing presumably comes from beaulieujones2021, which is not in this group. Because the two are co-cited the sentence holds as a whole, but Pencina alone covers only the incremental-value half.
- Proposed wording if you want each source to match exactly: "The useful measure is what a model adds beyond the information already available [pencina2008] and beyond what a clinician already knows [beaulieujones2021]." Alternatively keep the sentence as it is, if beaulieujones2021 is confirmed to support the clinician framing.

**Citation form: OK** (\citep).

---

## shi2025

**Link/metadata: OK.** Crossref gives "Automated longitudinal treatment response assessment of brain tumors: A systematic review", Shi T, Kujawa A, Linares C, Vercauteren T, Booth TC. It is in Neuro-Oncology 27(8):1946-1971, published online 2025-02-12 and in the print issue 2025-09. Everything matches.

**Sentence:** "Of 20 studies of automated response assessment in brain tumours, 3 stated that they had considered clinical characteristics." **SUPPORTED.**
- The abstract says: "Twenty (including 17 retrospective and 3 prospective) studies were included".
- The Discussion says: "few studies (15.0%, 3/20) explicitly stated that they considered relevant clinical characteristics important for the final longitudinal treatment response assessment."
- The scope is adult brain tumours ("adult brain tumor automated treatment response assessment studies using ML"). That is consistent with the sentence.

**Citation form: OK** (\citep, on the clause it supports). The preceding sentence's \citep{park2020} is not in this group.

**Fix:** none.

---

## vancalster2019

**Link/metadata: OK.** Crossref gives "Calibration: the Achilles heel of predictive analytics", Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW. It is in BMC Medicine 17(1), article 230, 2019. Everything matches.
- Optional: Crossref and the article also list the group author "On behalf of Topic Group 'Evaluating diagnostic tests and prediction models' of the STRATOS initiative". Its omission is conventional and acceptable.

**Sentence:** "Calibration is summarised by the calibration intercept and slope." **SUPPORTED.** The paper says: "Weak calibration can be assessed by the calibration intercept and calibration slope. The calibration slope ... has a target value of 1 ... The calibration intercept, which is an assessment of calibration-in-the-large, has a target value of 0". The source also recommends calibration curves (moderate calibration) where samples are large enough. The sentence describes only what the manuscript reports, so that is fine.

**Citation form: OK** (\citep).

**Fix:** none.

---

## yu2022

**Link/metadata: OK.** Crossref gives "External Validation of Deep Learning Algorithms for Radiologic Diagnosis: A Systematic Review", Yu AC, Mohajer B, Eng J. It is in Radiology: Artificial Intelligence 4(3), article e210064, 2022. Everything matches.

**Sentence:** "Most deep learning algorithms for radiological diagnosis lose performance on external data." **SUPPORTED, with a slight scope generalisation.** The abstract says: "The vast majority (70 of 86, 81%) reported at least some decrease in external performance compared with internal performance". The population is published external-validation studies of image-based DL diagnosis, 2015-2021, so strictly the finding is "most externally validated algorithms reported lower external performance". This is acceptable as written.
- Optional tighter wording: "Most externally validated deep learning algorithms for radiological diagnosis performed worse on external data (70 of 86) [yu2022]."

**Citation form: OK** (\citep).
