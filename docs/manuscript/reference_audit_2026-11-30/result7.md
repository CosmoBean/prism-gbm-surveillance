# Reference audit, group 7

Sources: Crossref API (all DOIs), arXiv abs pages and full text (TRACE HTML v2, Romano arXiv PDF), PubMed and Europe PMC abstracts. No repository file was edited.

---

## beaulieujones2021

**Link/metadata: OK.** Crossref 10.1038/s41746-021-00426-3 gives "Machine learning for patient risk stratification: standing on, or looking over, the shoulders of clinicians?", Beaulieu-Jones BK, Yuan W, Brat GA, Beam AL, Weber G, Ruffin M, Kohane IS; npj Digital Medicine 4(1), article 62, 2021. The BibTeX matches; the first four authors are in the right order, followed by "others".

**Sentences:**
1. "Comparing a score with a simple model of what the clinician already knows [cite], here the time since radiotherapy and the enhancing tumour..." **SUPPORTED.** The abstract says: "These results provide a benchmark for predictive accuracy trained only on prior clinical actions ... For models to guide clinicians in individual decisions, performance exceeding these benchmarks is necessary." The cite sits on the general idea, and the PRISM-specific inputs come after it, which is correct.
2. "...in line with benchmarking models against information clinicians already hold [cite]." **SUPPORTED.** Same passage. The models "may derive their signal by looking over clinician's shoulders".
3. "The useful measure is what a model adds beyond what a clinician already knows [pencina2008, cite]." **SUPPORTED** for this source: "performance exceeding these benchmarks is necessary". pencina2008 is not in this group.

**Citation form: OK.** Every use is \citep and placed on the right clause.

**Fix:** none.

---

## dunn2023

**Link/metadata: OK.** Crossref gives Dunn R, Wasserman L, Ramdas A, "Distribution-Free Prediction Sets for Two-Layer Hierarchical Models", JASA 118(544):2491–2502. The print issue is dated 2023-10-02 and the paper was online 2022-05-09, so year = 2023 is correct.

**Sentence:** "When patients contribute several scans, the pooled scans are not exchangeable [cite], and because patients contribute different numbers of scans, weighting by patient makes the guarantee approximate." **SUPPORTED** for the clause the cite is on. The abstract says: "The validity of conformal prediction hinges on the exchangeability of the data, which does not hold when groups of observations come from distinct distributions, such as multiple observations on each patient in a medical database." The second clause, about patient weighting making the guarantee approximate, is not cited to Dunn. That is correct placement. Dunn's own methods (CDF pooling, subsampling) are not attributed to it.

**Citation form: OK.**

**Fix:** none.

---

## hatamizadeh2022

**Link/metadata: OK.** Crossref gives "Swin UNETR: Swin Transformers for Semantic Segmentation of Brain Tumors in MRI Images", Hatamizadeh A, Nath V, Tang Y, Yang D, Roth HR, Xu D; LNCS, BrainLes 2021, pp. 272–284, 2022. Crossref has no volume field. The book ISBN 978-3-031-08999-2 is BrainLes 2021 Part I, which is LNCS 12962, so the BibTeX value is consistent. This is from memory of the LNCS numbering and was not shown by Crossref.

**Sentences:**
1. "The comparison segmenter is the Swin UNETR [cite] released in MONAI [cardoso2022monai] for BraTS 2021." **SUPPORTED.** The paper is the Swin UNETR BraTS 2021 challenge submission, from NVIDIA and MONAI (arXiv 2201.01266).
2. "This model is an ensemble of nnU-Net, MedNeXt and Swin UNETR [cite] networks..." **SUPPORTED** as a citation for the architecture. Whether the ensemble really contains these networks depends on the kofler2025 or BraTS 2024 winner source, which is outside this group.
3. "We compare this segmenter with Swin UNETR [cite] trained on BraTS 2021 [baid2021]..." **SUPPORTED.**

**Citation form: OK.**

**Fix:** none.

---

## kwon2023

**Link/metadata: OK.** Crossref gives Kwon W, Li Z, Zhuang S, Sheng Y, Zheng L, Yu CH, Gonzalez J, Zhang H, Stoica I, "Efficient Memory Management for Large Language Model Serving with PagedAttention", Proc. 29th Symposium on Operating Systems Principles (SOSP '23), ACM, pp. 611–626, 2023. All fields match.

**Sentence:** "...served with the vLLM library [cite]..." **SUPPORTED.** This is the paper that introduces vLLM and PagedAttention, and it is the canonical vLLM citation.

**Citation form: OK.**

**Fix:** none.

---

## ostrom2023

**Link/metadata: OK.** Crossref gives "CBTRUS Statistical Report: Primary Brain and Other Central Nervous System Tumors Diagnosed in the United States in 2016—2020", Ostrom QT, Price M, Neff C, Cioffi G, Waite KA, Kruchko C, Barnholtz-Sloan JS; Neuro-Oncology 25(Supplement_4):iv1–iv99, 2023. The en dash in "2016--2020" is a typographic variant and is fine.

**Sentence:** "In the United States, gliomas make up about a quarter of all primary brain and other central nervous system tumours, and glioblastoma alone about half of the malignant ones [cite]." **SUPPORTED.** The abstract (PMID 37793125) says: "Gliomas accounted for 26.3% of all tumors. The most commonly occurring malignant ... histopathology was glioblastoma (14.2% of all tumors and 50.9% of all malignant tumors)."

**Citation form: OK.**

**Fix:** none.

---

## romano2020

**Link/metadata: OK.** Crossref gives "With Malice Toward None: Assessing Uncertainty via Equalized Coverage", Romano Y, Barber RF, Sabatti C, Candès E; Harvard Data Science Review 2(2), 2020. All fields match. The arXiv version is titled "Towards", but the BibTeX correctly follows the journal's "Toward".

**Sentence:** "The 80% holds on average over scans when new patients are exchangeable with the calibration patients, meaning that swapping them would not change the joint distribution of their data [romano2020, barber2021limits, mehrtens2023]." **SUPPORTED, but a weak fit as the lead cite.** Romano does rest its guarantees on exchangeability: "under no assumption other than that of having samples that are drawn exchangeably—e.g., they may be drawn i.i.d." and "Theorem 1. If (Xi,Ai,Yi) ... are exchangeable, then ... P{Yn+1 ∈ Ĉ | An+1 = a} ≥ 1−α". However, its theorems are group-conditional (equalized) coverage. It does not state the "swapping ... joint distribution" definition. The marginal "on average over scans" claim is carried by barber2021limits, which is not in this group. Romano is the natural source for the group-conditional (Mondrian) sets that the manuscript mentions in its conformal paragraph ("we also computed group-conditional (Mondrian) sets"), and that sentence has no citation.

**Citation form: OK.**

**Proposed fix (optional):** keep the sentence as it is. Also add \citep{romano2020} to "we also computed group-conditional (Mondrian) sets", which Romano directly supports. Alternatively, move romano2020 to that sentence. Check the citation-congruence rule and LOCKED.md before editing.

---

## tarek2026

**Link/metadata: OK.** On arXiv, 2606.30313 is "TRACE: A Concept Bottleneck Model for Longitudinal 3D Glioblastoma Response Assessment" by Alia Tarek, Hamsa Saberr, Hamza Elghonemy, Youssef Afify, Tamer Basha, Omair Shahzad Bhatti, Abdulrahman M. Selim, Hasan Md Tusfiqur Alam, Daniel Sonntag. v1 was submitted 29 Jun 2026 and v2 on 1 Jul 2026. The DOI 10.48550/arXiv.2606.30313 matches. The authors, their order and the year all match. Optional: arXiv notes it was "Accept[ed] in the EXPLIMED ... workshop in IJCAI 2026", which could go in a note.

**Sentences:**
1. "...and that the interval between scans influenced a model built on the RANO rules at LUMIERE [cite]." **SUPPORTED.** TRACE is a "RANO 2.0-aligned concept bottleneck model" evaluated "Using 5-fold patient-wise cross-validation on the LUMIERE dataset". The scan interval is a passthrough concept. The Limitations section says: "Second, time_gap has a strong effect on the output, suggesting that scan interval captures dataset-level signal in LUMIERE". Nuance: by CaCE-TV, time_gap "ranks thirteenth ... (0.069) but remains noteworthy as the highest-ranked non-imaging metadata concept." "Influenced" is fair. No stronger wording (for example "dominated") should be used.
2. "The interval between scans affected a model built on the RANO rules [cite]." **SUPPORTED.** Same evidence.
3. Table row "RANO category per scan pair, LUMIERE | Separate scores No | Per-scan uncertainty n/r | Basis by design Yes | Tested elsewhere None | Written report No | Local n/r". **SUPPORTED.** The task is 4-class RANO per baseline/follow-up pair (361 pairs, LUMIERE only). Basis by design: RANO graph with deterministic nodes. Tested elsewhere: the paper says "We therefore restrict the main experiments to LUMIERE ... External validation remains an important future direction" (Appendix A.6). No per-scan uncertainty is reported; the only "uncertainty" in the text refers to per-class estimates. There is no report generation.

**Citation form: OK.** \citet in the table, where the author name is the row label, and \citep in the prose.

**Fix:** none.

---

## wen2010

**Link/metadata: OK.** Crossref and PubMed (PMID 20231676) give Wen PY, Macdonald DR, Reardon DA, et al. (19 authors), "Updated Response Assessment Criteria for High-Grade Gliomas: Response Assessment in Neuro-Oncology Working Group", J Clin Oncol 28(11):1963–1972, 2010. All fields match.

**Sentence:** "Pseudoprogression follows chemoradiotherapy in 20--30% of patients [cite]." **PARTLY (scope).** The abstract says: "chemoradiotherapy for newly diagnosed glioblastomas results in transient increase in tumor enhancement (pseudoprogression) in 20% to 30% of patients". The number is right. The source limits it to newly diagnosed glioblastoma, while the manuscript's sentence makes it general.

**Citation form: OK.**

**Proposed fix:** "Pseudoprogression follows chemoradiotherapy in 20--30\% of patients with newly diagnosed glioblastoma \citep{wen2010}." This is only needed if the surrounding context does not already establish glioblastoma. Check LOCKED.md first.
