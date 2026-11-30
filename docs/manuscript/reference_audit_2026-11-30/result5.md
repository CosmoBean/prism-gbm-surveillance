# Reference audit, group 5

Sources used: Crossref API (all DOIs), arXiv abs page (2107.02314), PubMed efetch (Kim 2019, Mukherjee 2023, Weinberg 2018), Europe PMC full-text XML (Gomaa 2025, PMC12085623), PMC article page (Kim 2019, PMC6380413), the OUP advance-article page (Zhang 2026, noag259), the Hugging Face model cards for Qwen3.5 (the qwen.ai blog renders only with JS), and the BT-RADS follow-up template PDF (btrads.com, already in the scratchpad).

---

## baid2021

**Link/metadata: OK.** arXiv 2107.02314 has the title "The RSNA-ASNR-MICCAI BraTS 2021 Benchmark on Brain Tumor Segmentation and Radiogenomic Classification". The author order starts Baid, Ghodasara, Mohan, Bilello, Calabrese, Colak, which matches the entry. It was submitted 2021-07-05. The DOI 10.48550/arXiv.2107.02314 is correct.

**Sentences**
- "BraTS 2021 contains scans taken before surgery." This is **SUPPORTED**. The abstract says: "...in pre-operative baseline mpMRI data from 2,040 patients."
- "...Swin UNETR trained on BraTS 2021 \citep{baid2021}..." This is **SUPPORTED**, because the citation only identifies the dataset.

**Citation form: OK.** Both uses are parenthetical \citep, and each sits on the dataset name.

**Fix:** none.

---

## dice1945

**Link/metadata: OK.** Crossref gives Dice, Lee R., "Measures of the Amount of Ecologic Association Between Species", Ecology 26(3):297-302, July 1945.

**Sentence:** "Agreement with the supplied masks is measured by the Dice overlap." This is **SUPPORTED**, since this paper is the original source of the coefficient.

**Citation form: OK.**

**Fix:** none.

---

## gomaa2025

**Link/metadata: OK.** Crossref gives Gomaa, Ahmed; Huang, Yixing; Stephan, Pluvio; ... (23 authors). The title matches. Venue is Scientific Reports 15(1), article number 17133, published online 2025-05-17. The "pages = {17133}" field holds the article number, which is acceptable.

**Sentences**
1. "Earlier studies also found that clinical data alone matched MRI alone in an external test of 20 patients \citep{gomaa2025}, ..."
2. "In this setting, a model of clinical data alone matched one using MRI alone on an external test set of 20 patients \citep{gomaa2025}."

Both are rated **PARTLY**.
- The n = 20 external test is correct. The abstract says: "the GlioCMV progression dataset from the University Hospital Erlangen (UKER) (n = 20) for testing".
- "Matched" undersells the result a little. Table 3 ("Performance on the external test based on input modality") gives:
  - MRI: AUC 0.659 ± 0.065 (ensemble 0.717)
  - Clinical Data: AUC 0.698 ± 0.026 (ensemble 0.727)
  - The text says: "the clinical data outperformed the imaging modality across all metrics except for specificity."
  - "Matched" is defensible given the small differences and n = 20. The most precise wording is "performed at least as well as" or "slightly outperformed".
- The "clinical data" branch is not purely clinical. It is the structured-feature branch and includes radiotherapy-dose features taken from the RT plan ("extract the dose-related features, namely mean, min, median, and D98 dose"). The SHAP analysis (Fig. 3) ranks dose features among the inputs of that structured model. Calling it "clinical data alone" is therefore slightly loose.

**Table row (\citet as row label).** Task "Pseudoprogression or progression": consistent. "Compared only": consistent, because single-modality models are compared but no separate scores are shown per patient. "1 cohort" tested elsewhere: consistent (UKER). "n/r" per-scan uncertainty: consistent with what I read.

**Citation form: OK.** \citep in the prose and \citet as a table row label, which is standard for author-named rows.

**Proposed fix (optional, minor):** "...a model of clinical and treatment data alone performed at least as well as one using MRI alone (AUC 0.73 vs 0.72) on an external test set of 20 patients". Alternatively keep "matched" and change "clinical data" to "clinical and radiotherapy data".

---

## kim2019

**Link/metadata: OK.** Crossref and PubMed give Kim JY, Park JE, Jo Y, Shim WH, ... Kim HS, Neuro-Oncology 21(3):404-414. The print issue is 2019-02-19 and it was online 2018-08-11, so 2019 (the volume year) is the right year.

**Sentence:** "Adding them improved a radiomics model developed in 61 patients and tested in 34 others." This is **PARTLY** (minor, an omission).
- The numbers are confirmed. The abstract says: "The model was developed from ... 61 glioblastomas" and "validated with an external cohort (n = 34) imaged on a different scanner and internal prospective registry data (n = 23)".
- The improvement is confirmed: "multiparametric radiomics model (AUC, 0.90) showed significantly better performance than ... a single radiomics model using conventional MRI (AUC, 0.76, P = 0.012)".
- "Tested in 34 others" leaves out the second test set (23 prospective internal patients). It is not wrong, but it is incomplete.

**Table row:** "Pseudoprogression within 12 weeks, with diffusion and perfusion" is **SUPPORTED**. The full text (PMC) says: "newly developed or enlarging (>25%) and measurable contrast-enhancing lesions within 12 weeks of completing CCRT". "1 cohort" tested elsewhere is also consistent: the external cohort came from Seoul National University.

**Citation form: OK.**

**Proposed fix (optional):** "...developed in 61 patients and tested in 34 patients from another hospital" (makes clear the 34 are the external set). Or, for completeness: "...tested in 34 patients at another hospital and 23 prospectively enrolled patients".

---

## mukherjee2023

**Link/metadata: OK.** Crossref and PubMed give Mukherjee P, Hou B, Lanfredi RB, Summers RM, "Feasibility of Using the Privacy-preserving Large Language Model Vicuna for Labeling Radiology Reports", Radiology 309(1):e231147, October 2023.

**Sentence:** "Open-weight models run on site can label chest radiograph reports \citep{mukherjee2023}..." This is **SUPPORTED**. The abstract says: "an alternative LLM (Vicuna-13B) that can be run locally for labeling radiography reports. ... Chest radiography reports from the MIMIC-CXR and NIH data sets". It also says outputs "showed moderate to substantial agreement with existing labelers".

**Citation form: OK.** The citation sits on its own clause, separate from the nowak2025 clause.

**Fix:** none.

---

## qwen2026b

**Link/metadata: OK.** The bib entry matches, word for word, the citation the Qwen team gives on every Qwen3.5 model card (e.g. huggingface.co/Qwen/Qwen3.5-35B-A3B, Qwen3.5-2B):
- title = {{Qwen3.5}: Towards Native Multimodal Agents}
- author = {{Qwen Team}}
- month = {February}, year = {2026}
- url = {https://qwen.ai/blog?id=qwen3.5}

The blog page is rendered by JavaScript and returned no text to a fetch, so I confirmed the title and URL through the model cards. Each card also says "please refer to our blog post Qwen3.5 (https://qwen.ai/blog?id=qwen3.5)".

**Caption claim:** "Qwen3.5 2B, 4B and 9B ... and Qwen3.5-35B-A3B" is **SUPPORTED**. All four models exist under the Qwen org on Hugging Face:
- Qwen3.5-2B, created 2026-02-28
- Qwen3.5-4B, created 2026-02-27
- Qwen3.5-9B, created 2026-02-27
- Qwen3.5-35B-A3B, created 2026-02-24

Each card points to this blog post.

**Citation form: OK.** Parenthetical \citep after the model names.

**Fix:** none.

---

## taal2008

**Link/metadata: OK.** Crossref gives Taal W, Brandsma D, de Bruin HG, ... van den Bent MJ, "Incidence of early pseudo-progression in a cohort of malignant glioma patients treated with chemoirradiation with temozolomide", Cancer 113(2):405-410, 2008.

**Sentence:** "In one cohort, half of the patients whose first scan after radiotherapy looked progressive had pseudoprogression." This is **SUPPORTED**. The abstract says: "In 36 patients (42%) the first follow-up scan 4 weeks after the end of RT indicated disease progression. Of these 36 patients, 18 (50%) were diagnosed with pseudo-progression." The cohort was malignant glioma treated with RT/TMZ, which fits the context.

**Citation form: OK.**

**Fix:** none.

---

## weinberg2018

**Link/metadata: OK.** Crossref and PubMed give Weinberg BD, Gore A, Shu HG, Olson JJ, Duszak R, Voloschin AD, Hoch MJ, J Am Coll Radiol 15(5):767-771, May 2018 (Epub 2018 Mar 2). Seven authors in the same order as the entry. Pages and DOI are correct.

**Sentences**
1. "After the structured BT-RADS was adopted \citep{weinberg2018}, reports mentioned bevacizumab and MGMT status more often \citep{zhang2020}." This is **SUPPORTED** for this key. Weinberg 2018 is the paper that introduces BT-RADS and describes its management-based structured reporting at Emory. The finding after adoption is attributed to zhang2020, which is not in this group.
2. "The page carries the timing, comparison and change elements of the BT-RADS follow-up template \citep{btradsweb,weinberg2018}..." This is **SUPPORTED** through the joint citation.
   - The BT-RADS follow-up template (btrads.com, v1.03 short sample) contains all three element types:
     - timing: "Surgical History: [last surgery date] / Radiation History: [radiation completion date] / Relevant Medications"
     - comparison: "COMPARISON:"
     - change: "[No change in extent of nonenhancing FLAIR abnormality.]" and "[No change in extent of enhancing component at primary site.]"
   - **COULD NOT VERIFY** whether the Weinberg 2018 full text itself shows the template. The paper is closed access (JACR returned 403; Unpaywall/OpenAlex report it as closed) and PubMed has no abstract. Because btradsweb is co-cited, the claim is covered either way.

**Citation form: OK.**

**Fix:** none required.

---

## zhang2026meta

**Link/metadata: OK.** Crossref gives Zhang X, Guo X, Wang Y, Wagstyl K, Booth TC, "MRI-based machine learning to differentiate true progression from pseudoprogression in glioblastoma: An updated systematic review and meta-analysis", Neuro-Oncology, article noag259, published online 2026-10-19. It is an advance article, so no volume or issue has been assigned yet. That is consistent with the entry, which has none.

**Sentences**
1. "In a meta-analysis of 31 studies separating true progression from pseudoprogression in glioblastoma, seven external test cohorts gave a pooled AUC of 0.81, against 0.91 for internal test cohorts." This is **SUPPORTED**. The abstract says: "Thirty-one studies ... were included. Seven external test cohorts, including 219 patient observations ... summary area under the receiver operating characteristic curve (AUC) was 0.81 (bootstrap 95% CI, 0.69-0.91). Internal test cohorts showed higher apparent performance than external cohorts (AUC, 0.91 vs 0.81)". For context, the source adds that the difference "was not statistically significant (... P = .12)". The sentence does not misstate this.
2. "The combined model reached 0.79 at LUMIERE and 0.81 at UCSF-ALPTDG, the same as the pooled AUC of 0.81 for earlier models separating true progression from pseudoprogression at another institution." This is **PARTLY**.
   - "At another institution" is supported. The full text (OUP) says: "External test cohorts were defined as held-out cohorts from a separate institution."
   - The problem is "the same as". It applies to both numbers, but 0.79 is not the same as 0.81. Only UCSF-ALPTDG equals it.
   - Proposed wording: "...0.79 at LUMIERE and 0.81 at UCSF-ALPTDG, in line with the pooled AUC of 0.81 (95% CI 0.69-0.91) for earlier models separating true progression from pseudoprogression at another institution." Alternatively, "close to the pooled AUC of 0.81", which matches sentence 3.
3. "Without retraining, the combined model was close to earlier models tested at another institution, with 0.79 at LUMIERE and 0.81 at UCSF-ALPTDG against a pooled 0.81 ..." This is **SUPPORTED**, given the definition quoted above.
4. Table caption "...pooled AUCs of a meta-analysis ... (seven external test cohorts)" is **SUPPORTED**. Note that the caption says AUCs (plural). If the table also lists the internal 0.91, the parenthetical "(seven external test cohorts)" covers only one of the two. The source gives "Eight internal test cohorts comprising 260 patients ... AUC of 0.91 (bootstrap 95% CI, 0.86-0.94)". If the internal value appears, consider "(seven external and eight internal test cohorts)".

**Citation form: OK.** All are \citep and sit at the end of the clause they support.

**Fix:** sentence 2 needs the wording change above. Optionally make the table caption's cohort parenthetical complete.
