# Reference audit, group 9

Sources: Crossref API record for every DOI, plus the abstract or full text. Full text came from PMC for Thust (PMC6028837) and Hoebel (PMC10831514), from ar5iv/arXiv 1707.08052 for Wiseman, and from the NSF PAR accepted manuscript (par.nsf.gov/servlets/purl/10100409) for Pawar. For Brandes, Leone, Field and Rudin I relied on the Crossref and Semantic Scholar abstracts, which are enough for the claims made.

---------------------------------------------------------------------
## brandes2008

**Link/metadata: OK.** DOI 10.1200/JCO.2007.14.8163 resolves to Brandes AA, Franceschi E, Tosoni A, Blatt V, ... "MGMT Promoter Methylation Status Can Predict the Incidence and Outcome of Pseudoprogression After Concomitant Radiochemotherapy in Newly Diagnosed Glioblastoma Patients", J Clin Oncol 26(13):2192-2197, 2008. All fields match.

**Sentence:** "It occurs more often when the promoter of the MGMT gene is methylated \citep{brandes2008}." **SUPPORTED.**
Abstract: "PsPD was recorded in 21 (91%) of 23 methylated MGMT promoter and 11 (41%) of 27 unmethylated MGMT promoter (P = .0002) patients." Those denominators are the patients with lesion enlargement. Over the whole cohort the rates are 21/36 vs 11/67, so the direction holds either way. (The second clause of that line cites taal2008, which is not in this group.)

**Citation form: OK.** \citep, parenthetical, placed on the clause it supports.

**Fix:** none.

---------------------------------------------------------------------
## field2007

**Link/metadata: OK.** DOI 10.1111/j.1467-9868.2007.00593.x resolves to Field CA, Welsh AH, "Bootstrapping Clustered Data", JRSS-B 69(3):369-390, 2007. All fields match.

**Sentence:** "Every interval is a 95% CI from 2,000 bootstrap samples of patients \citep{field2007} ..." **SUPPORTED** as the methodological reference for resampling patients (clusters) rather than scans.
Abstract: "the cluster bootstrap gives consistent estimates under both the transformation and the random-effect model."
The 2,000 and 1,000 replicate counts are the authors' own choices; the source is not cited for them. Scope note: the paper's theory covers variance estimates for one-way arrays, not percentile CIs for AUC. It is still a standard citation for patient-level resampling.

**Citation form: OK.**

**Fix:** none.

---------------------------------------------------------------------
## hoebel2024

**Link/metadata: OK.** DOI 10.1148/ryai.220231 resolves to Hoebel KV, Bridge CP, Ahmed S, Akintola O, ... "Expert-centered Evaluation of Deep Learning Algorithms for Brain Tumor Segmentation", Radiol Artif Intell 6(1):e220231, 2024. Crossref gives e220231 as the article number, which the BibTeX holds in the pages field. That is fine.

**Sentence:** "Experts disagree about the quality of the same glioma segmentation, and their own outlines of the same tumour overlap only in part \citep{hoebel2024}." **SUPPORTED.**
- First clause: "low interrater agreement (Krippendorff α, 0.34) in experts' segmentation quality perception" (60 postoperative glioblastoma cases).
- Second clause (full text, Results): "the average Dice score for the interreader agreement was 0.64 (Fig S2)". The methods say a third expert's manual annotations of a subset were "used only to provide an estimate of interrater variability."
- Scope: postoperative glioblastoma, FLAIR abnormality. That is consistent with "glioma".

**Citation form: OK.**

**Fix:** none needed. Hoebel also explicitly supports the preceding post-treatment clause (see pawar2019). Discussion: "due to the presence of treatment-related changes in addition to the naturally blurry tumor outlines, the manual and automatic segmentation of postoperative gliomas is more challenging than the segmentation on preoperative images."

---------------------------------------------------------------------
## leone2023

**Link/metadata: OK.** DOI 10.1093/noajnl/vdad016 resolves to Leone R, Meredig H, Foltyn-Dumitru M, Sahm F, ... Neuro-Oncol Adv 5(1):vdad016, 2023. The title matches.

**Sentence:** "In 105 patients with suspected pseudoprogression, however, they [diffusion and perfusion MRI] did not significantly improve on clinical data and MGMT status \citep{leone2023}." **SUPPORTED.**
- Abstract: "105 patients with GB who developed a suspected imaging PsPD in the first 7 months after standard CRT".
- Abstract: "A model based on clinical data and MGMT methylation status yielded ... AUC = 0.69 ... the addition of median ADC and nrCBV values resulted in a nonsignificant increase in performance (AUC = 0.71, 95% CI 0.57-0.85, P = .416)."
- The antecedent of "they" (diffusion and perfusion MRI, from the previous two sentences) is correct.

The booth2022 sentences that follow in the group file belong to another key.

**Citation form: OK.**

**Fix:** none.

---------------------------------------------------------------------
## pawar2019

**Link/metadata: OK.** DOI 10.1016/j.camwa.2019.04.026 resolves to Pawar A, Zhang YJ, Anitescu C, Rabczuk T, "Joint image segmentation and registration based on a dynamic level set approach using truncated hierarchical B-splines", Comput Math Appl 78(10):3250-3267, 2019. All fields match.

**What the paper is:** a variational, atlas-based joint segmentation and nonrigid registration method using level sets and THB-splines. Experiments use synthetic shapes (C-shape, triangle, bunny), healthy brain MRI from BrainWeb (white and grey matter labels, 10 image pairs, 12 materials) and lung CT. Full text: "we conduct an experiment for the joint segmentation and registration of brain MRI images taken from Brainweb database". The paper has no tumours, no surgery, no resection cavity, no radiotherapy and no treatment changes.

**Sentence:** "After surgery and radiotherapy the scan contains a resection cavity and treatment changes, which make segmentation \citep{pawar2019} harder, ..." **NOT SUPPORTED** for what a reader will take the citation to support, namely that post-treatment changes make segmentation harder. Placing it on the noun "segmentation" only works if it is read as "segmentation (a method, e.g. ...)". A reader will read it as evidence for "harder", and the paper says nothing about post-treatment scans.

**Citation form:** \citep is formally correct, but the mid-phrase placement ("segmentation \citep{} harder") is incongruent and reads awkwardly.

**Proposed fix:**
1. Take pawar2019 off the "harder" clause. Support that clause with sources that state it: hoebel2024 (Discussion, quoted above) and/or deverdier2024 (BraTS 2024 post-treatment challenge). For example: "...the scan contains a resection cavity and treatment changes, which make segmentation harder \citep{hoebel2024}, and the BraTS 2024 challenge was set up for this setting \citep{deverdier2024}." Re-verify deverdier2024 for this wording; it is in another group.
2. The most congruent place for pawar2019 is a sentence about segmentation methods themselves. Option A, in the Introduction at line 84: "The image measurements themselves depend on how the tumour is outlined, by methods that range from variational approaches that segment and register images jointly \citep{pawar2019} to deep networks such as those of the BraTS challenges \citep{deverdier2024}." Option B, in Methods, Stage 1 (line 329): one clause contrasting classical level-set or atlas-based segmentation-with-registration \citep{pawar2019} with the deep-learning segmenter PRISM uses. Option A is the lighter edit. Either one needs author approval and must be checked against LOCKED.md.

---------------------------------------------------------------------
## rudin2019

**Link/metadata: OK.** DOI 10.1038/s42256-019-0048-x resolves to Rudin C, "Stop explaining black box machine learning models for high stakes decisions and use interpretable models instead", Nat Mach Intell 1(5):206-215, 2019 (published 13 May 2019). All fields match.

**Sentence:** "A model that is interpretable by design is therefore preferable \citep{rudin2019}." **SUPPORTED.**
Abstract: "trying to explain black box models, rather than creating models that are interpretable in the first place, is likely to perpetuate bad practice ... The way forward is to design models that are inherently interpretable." The paper names healthcare as a high-stakes domain. The "therefore" follows from the preceding saliency-map sentences, which matches Rudin's argument against post-hoc explanation.

**Citation form: OK.**

**Fix:** none.

---------------------------------------------------------------------
## thust2018

**Link/metadata: OK.** DOI 10.1007/s00330-018-5314-5 resolves to Thust SC, Heiland S, Falini A, Jäger HR, Waldman AD, Sundgren PC, Godi C, ... "Glioma imaging in Europe: A survey of 220 centres and recommendations for best clinical practice", Eur Radiol 28(8):3306-3317, 2018. All fields match.

**Sentence:** "Of 220 centres answering a European survey, 60% assessed follow-up scans qualitatively, 27% applied RANO and 23% used a reporting template \citep{thust2018}." **SUPPORTED.**
- Abstract: "Responses were received from 220 institutions ... For follow-up, most sites (60%) issue qualitative reports, while 27% report an assessment according to the RANO criteria. A minority of sites use a reporting template (23%)."
- Results: "most respondents (60.6 %) undertook a qualitative assessment, and a smaller group (27.1 %) obtained measurements according to the RANO criteria. Less than a quarter (23.3 %) of institutions incorporated a reporting template".
- Minor: 60.6% rounds to 61%. 60% matches the source's own abstract, so it is acceptable. I could not check whether all 220 centres answered this item; the counts are in online Supplement 2, Table 9, which I did not access.

**Citation form: OK.**

**Fix:** optional. Use 61% to match the full-text 60.6%, or keep 60% as in the source abstract.

---------------------------------------------------------------------
## wiseman2017

**Link/metadata: OK.** DOI 10.18653/v1/D17-1239 resolves to Wiseman S, Shieber S, Rush A, "Challenges in Data-to-Document Generation", Proc. EMNLP 2017, pp. 2253-2263. All fields match.

**Sentence 1:** "Neural systems that write text from tables misstate many of the numbers they report \citep{wiseman2017}." **SUPPORTED.**
- Full text §6.1: "on the gold documents, the extractive model reaches 92% precision. Using the Joint Copy model, generation only has a record generation (RG) precision of 47% indicating that relationships are often generated incorrectly. The best Conditional Copy system improves this value to 71% ... still far below gold."
- Table 2, test set: RG P% 60.27-71.82 for the neural models, against 99.30 for the template.
- Nuance: RG measures extracted (entity, value, type) records, not only numbers. Values in RotoWire are overwhelmingly numeric box-score statistics, so "numbers" is fair.

**Sentence 2:** "A learned extractor does so [tests generated text against its source record] for text generated from tables \citep{wiseman2017}." **SUPPORTED.**
Full text: "We introduce a series of extractive evaluation models ... exploiting the fact that post-hoc information extraction is significantly easier than generation". RG is the "precision ... of unique relations extracted from ŷ that also appear in s". The extractor is a trained (LSTM/CNN) relation classifier.

**Citation form: OK** in both places.

**Fix:** none.
