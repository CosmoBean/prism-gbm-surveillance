# Reference audit, group 6

Sources consulted: Crossref API (all journal/proceedings DOIs), DataCite API (Burdenko TCIA DOI), arXiv abs pages and full-text PDFs (1903.04684 Barber, 2306.09335 Ding, 2409.10829 ReXErr, 2506.13807 Kofler), Europe PMC abstracts (Gore PMID 30661977, Nowak PMID 39807977, Tanno PMID 39511432), Nature full text of Weller 2021 (nature.com/articles/s41571-020-00447-z).

---

## barber2021limits

**Link/metadata: OK.** Crossref for 10.1093/imaiai/iaaa017 gives "The limits of distribution-free conditional predictive inference", Information and Inference: A Journal of the IMA, 10(2), 455-482. Authors in order: Foygel Barber, Candès, Ramdas, Tibshirani. Online 25 Aug 2020, issue 15 Jun 2021, so the year 2021 is right.

**Sentence 1** ("The 80% holds on average over scans when new patients are exchangeable with the calibration patients ..."): **SUPPORTED** (for the citation). Abstract: "conformal prediction offer marginal coverage guarantees, where predictive coverage holds on average over all possible test points". Sec. 2.1: split conformal "makes no assumptions at all on the distribution of the data aside from requiring that the training data and the test point are exchangeable."
- A side note that is not a citation fault: the source's exchangeability is between data points. Treating patients as the exchangeable unit and then claiming coverage "on average over scans" is the manuscript's own design step. The source does not cover it.

**Sentence 2** ("The guarantee holds on average, not within each subgroup"): **SUPPORTED.** Sec. 2.2: marginal coverage "leaves open the possibility that entire regions of test points (e.g., subgroups of patients) are receiving inaccurate predictions." Sec. 1 gives an example: coverage "might for example have 0% chance of being accurate for patients under the age of 25, as long as this is averaged out".

**Sentence 3** ("the guarantee holds on average over scans rather than within each group"): **SUPPORTED** (same passages).

**Citation form: OK.** It is \citep, parenthetical, placed on the clause it supports.

**Fix:** none.

---

## ding2023

**Link/metadata: OK.** Crossref for 10.52202/075280-2817 gives "Class-Conditional Conformal Prediction with Many Classes", Advances in Neural Information Processing Systems 36, pp. 64555-64576, 2023. Authors in order: Ding, Angelopoulos, Bates, Jordan, Tibshirani. arXiv 2306.09335 is the same work.

**Sentence** ("... much as rare classes fall back to one pooled threshold in clustered conformal prediction"): **SUPPORTED.** Sec. 3: "The reason that we include the null cluster is to handle rare classes that do not have sufficient data to be confidently clustered". Also: "For classes assigned to the null cluster, we compare the conformal score against the quantile that would be obtained from running STANDARD on the proper calibration set". That q̂(null) is the quantile over all of I2, i.e. a pooled threshold.

**Citation form: OK.** It is \citep, placed on the analogy clause.

**Fix:** none.

---

## gore2019

**Link/metadata: OK.** Crossref for 10.1016/j.acra.2018.12.023 gives "Institutional Implementation of a Structured Reporting System: Our Experience with the Brain Tumor Reporting and Data System", Academic Radiology 26(7):974-980, July 2019. Authors: Gore A, Hoch MJ, Shu H-KG, Olson JJ, Voloschin AD, Weinberg BD. All match.

**Sentence 1** ("... BT-RADS follow-up template, whose adoption was followed by higher ratings of report consistency"): **SUPPORTED.** Abstract: "After implementing BT-RADS, respondents reported improved attitudes across multiple areas including: report consistency (4.3 vs. 3.4; p < 0.001)". The wording "followed by" fits the design, which was a pre/post survey (53 vs 38 respondents, not paired) and cannot show cause.

**Sentence 2** ("They were also rated more consistent by the clinicians and radiologists caring for these patients"): **SUPPORTED.** The survey was "sent to faculty members, house staff members, and nonphysician providers at our institution who participate in the direct care of brain tumor patients". The Conclusion says "among radiologists and referring providers involved in the care of brain tumor patients". Consistency was 4.3 vs 3.4.
- Minor: "They" refers back to BT-RADS reports from the zhang2020 sentence. Both studies are from the same (Emory) group, so the link holds. No change needed.

**Citation form: OK.** It is \citep in both sentences.

**Fix:** none.

---

## kofler2025

**Link/metadata: OK.** arXiv 2506.13807 gives "BraTS orchestrator : Democratizing and Disseminating state-of-the-art brain tumor image analysis", submitted 13 Jun 2025, v1 only, with no journal reference. The listed authors begin Kofler, Rosier, Astaraki, Baid, Möller, Buchner, matching the bib order followed by "others". The DOI 10.48550/arXiv.2506.13807 is the standard arXiv DOI.

**Sentence** ("... ensemble of nnU-Net, MedNeXt and Swin UNETR networks, run from the container distributed with the BraTS orchestrator"): **SUPPORTED.** Sec. 1: broad compatibility "is facilitated through Docker containerization technology". Table 3 ("Summary of the top-performing segmentation algorithms in BraTS 2024 challenges") lists, for GLI-post, "Ferreira et al. [17] ... nnU-Net, MedNeXt, Swin UNETR ... model ensembling".

**Citation form: OK.** It is \citep, placed on the orchestrator clause. The architecture citations sit on their own clauses.

**Fix:** none.

---

## nowak2025

**Link/metadata: OK.** Crossref for 10.1148/radiol.240895 gives the matching title, Radiology 314(1), article e240895, January 2025. All 12 authors are listed and are in the same order as the bib.

**Sentence** ("Open-weight models run on site can ... extract their findings comparably to closed models"): **SUPPORTED.**
- Abstract result: "the highest zero-shot macro-averaged F1 score was observed for GPT-4o (92.4% ...); GPT-4o ... was comparable in performance to several open-weights LLMs (top three: Mistral-Large ... 92.6% ...; Llama-3.1-70b ... 92.2% ...)".
- Abstract conclusion: "privacy-ensuring open-weights LLMs being competitive with closed-weights GPT-4o".
- Scope note: the head-to-head comparison with closed models was zero-shot on the public English Indiana dataset (3927 reports). The sentence's general wording is acceptable.

**Citation form: OK.** It is \citep.

**Fix:** none.

---

## rao2025rexerr

**Link/metadata: OK.** Crossref for 10.1142/9789819807024_0006 gives "ReXErr: Synthesizing Clinically Meaningful Errors in Diagnostic Radiology Reports", in Biocomputing 2025 (Pacific Symposium on Biocomputing 2025, proceedings vol. 30), pp. 70-81. Authors in order: Rao, Zhang, Acosta, Adithan, Rajpurkar. Crossref dates the online issue to Nov/Dec 2024, but PSB 2025 / vol. 30 is the standard citation year. arXiv 2409.10829 is the same work.

**Sentence** ("Language models can plant errors in chest radiograph reports to build data sets for developing and testing methods that correct them"): **SUPPORTED.**
- Abstract: "ReXErr, a methodology that leverages Large Language Models to generate representative errors within chest X-ray reports ... has the potential to aid in the development and evaluation of report correction algorithms".
- Full text: "GPT-4o was then used to inject the errors". The method is applied to "reports from the MIMIC-CXR train, dev, and test sets" in order to "generate large datasets and train models for the identification and revision of" errors.

**Citation form: OK.** It is \citep.

**Fix:** none.

---

## tanno2025

**Link/metadata: OK.** Crossref for 10.1038/s41591-024-03302-1 gives "Collaboration between clinicians and vision–language models in radiology report generation", Nature Medicine 31(2):599-608. It was online 7 Nov 2024 and in the Feb 2025 issue. The first three authors are Tanno, Barrett, Sellergren, matching the bib.

**Sentence** ("AI-written chest radiograph reports contained clinically significant errors"): **SUPPORTED.** Abstract: "Errors were observed in human-written reports and Flamingo-CXR reports, with 24.8% of in/outpatient cases containing clinically significant errors in both report types, 22.8% in Flamingo-CXR reports only and 14.0% in human reports only."
- Optional note: the source also found such errors in human-written reports. The sentence is not wrong for leaving this out.

**Citation form: OK.** It is \citep.

**Fix:** none.

---

## weller2021

**Link/metadata: OK.** Crossref for 10.1038/s41571-020-00447-z gives "EANO guidelines on the diagnosis and treatment of diffuse gliomas of adulthood", Nature Reviews Clinical Oncology 18(3):170-186. It was online 8 Dec 2020 and in the Mar 2021 issue. The authors begin Weller, van den Bent, Preusser, Le Rhun, matching the bib.

**Sentence 1** ("After treatment, patients are followed with MRI every few months, and each scan feeds a decision: continue treatment, scan again sooner, or change treatment"): **SUPPORTED**, though the three-way framing is the authors' own summary. "Monitoring and follow-up assessments" says:
- "After the completion of therapy, an initial interval between scans of 2–6 months is common practice".
- "in the event of suspected disease progression, short-term control MRI within 4–8 weeks might be reasonable to confirm progression".
- "in case of doubt, rescanning after shorter intervals (4–8 weeks) is a pragmatic approach".
- Treatment at recurrence is set out in the therapy sections.

The guideline never lists the three options as one decision, but each option is grounded in it.

**Sentence 2** ("Clinicians therefore read each scan against the time since treatment"): **SUPPORTED.** "Pseudoprogression (typically after chemoradiotherapy or immunotherapy) and pseudoresponse ... are most likely to occur during the first 3 months of treatment but can also occur later. Particular attention is needed when interpreting scans during this period".

**Citation form: OK.** It is \citep in both sentences.

**Fix:** none required.

---

## zolotova2023burdenko

**Link/metadata: OK.** DataCite for 10.7937/E1QP-D183 gives "Burdenko's Glioblastoma Progression Dataset (Burdenko-GBM-Progression)", publisher The Cancer Imaging Archive, 2023, version 1, type Dataset. It has 13 creators, the first six being Zolotova, Golanov, Pronin, Dalechina, Nikolaeva, Belyashova, matching the bib.
- Optional: TCIA's suggested citation adds "(Version 1) [Data set]". Adding it to the howpublished/title field would follow TCIA's form.

**Sentence** ("further cohorts such as Burdenko ... to fill the small groups of scans"): **SUPPORTED** as a pointer to the dataset. DataCite description: "180 patients with primary glioblastoma ... Follow-up studies (from 1 to 8-time per patient) ... a treatment response status (tumour progression, tumour pseudoprogression, treatment response) are available for a subset of patients."
- Caveat: labels exist only "for a subset of patients", so the size of any gain in small groups is not guaranteed. The sentence makes no numeric claim, so this is fine.

**Citation form: OK.** It is \citep.

**Fix:** none.
- Non-citation note: in the extracted text, this future-work sentence comes right before the `\subsection*{Conclusion and Future Work}` heading, which means "Future work" is discussed just above a heading that also announces future work. This may only be an artefact of the extraction. Worth checking in main.tex that it is placed as intended.
