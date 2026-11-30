# Reference audit, group 4

Sources were checked on 2026-11-30 using Crossref, the arXiv API and PDFs, PubMed efetch, nature.com, NeurIPS proceedings, Hugging Face and the Alibaba Cloud blog mirror.

## badgeley2019
**Link/metadata: OK.** Crossref 10.1038/s41746-019-0105-1 gives "Deep learning predicts hip fracture using confounding patient and healthcare variables", npj Digital Medicine 2(1), article 31, 2019-04-30. Authors are Badgeley, Zech, Oakden-Rayner, Glicksberg, ... in that order.
**Sentence:** "Models learn shortcuts: signals that predict the label but are not what the reader cares about." **SUPPORTED.** The abstract says "All 20 variables could be individually predicted from a radiograph, with the best performances on scanner model (AUC = 1.00)". It also says that on a balanced test set "the model performed randomly (AUC = 0.52 ...), indicating that these variables were the main source of the model's fracture predictions."
**Form:** \citep, parenthetical, placed on the clause it supports. OK.
**Fix:** none.

## deverdier2024
**Link/metadata: OK.** arXiv 2405.18368 gives "The 2024 Brain Tumor Segmentation (BraTS) Challenge: Glioma Segmentation on Post-treatment MRI", submitted 2024-05-28. The first three authors are Maria Correia de Verdier, Rachit Saluja and Louis Gagnon, in that order.
**S1** ("BraTS 2024 challenge was set up for this setting"): **SUPPORTED.** The paper says: "The 2024 BraTS challenge is the first to focus on post-treatment gliomas ... utilizes a new dataset consisting only of post-treatment MRIs ... includes the resection cavity (RC) as a new tissue subregion."
**S2** ("training data drew on the UCSF dataset that UCSF-ALPTDG comes from and on scans from the University of Missouri"): **SUPPORTED.** Section 2.1 says: "Data was contributed from seven different academic medical centers ...: Duke University, University of California San Francisco (UCSF; which consists of the previously described UCSF Longitudinal Post-Treatment Diffuse Glioma [UCSF-LPTDG]) [17], University of Missouri Columbia ...". Table 1 lists "University of California San Francisco 600; University of Missouri Columbia 400". The title of ref [17] is "... (UCSF-ALPTDG) MRI Dataset". The pooled data were "divided into training (70%), validation (10%), and testing datasets (20%)". The paper gives no split by site, so the hedge "may have been trained on" is appropriate.
**S3** ("BraTS 2024 challenge for adult glioma after treatment"): **SUPPORTED.** The winning-model claim is attributed to ferreira2024, not to this paper.
**Form:** all \citep, each on the clause it supports. OK.
**Fix:** none.

## gemma2026
**Link/metadata: OK.** arXiv 2607.02770 gives "Gemma 4 Technical Report", 2026-07-02, first author "Gemma Team".
**S1, S2** (the Gemma-4 31B and E4B model names): **SUPPORTED.** The report gives the sizes as "effective 2.3B (E2B), effective 4.5B (E4B), 12B and 31B parameters", and its parameter table has rows "E4B" and "31B". The pass rates are PRISM's own results and are not attributed to the source.
**Form:** \citep placed right after the model name. OK.
**Fix:** none.

## ke2017
**Link/metadata: OK.** NeurIPS proceedings: "LightGBM: A Highly Efficient Gradient Boosting Decision Tree". Authors are Guolin Ke, Qi Meng, Thomas Finley, Taifeng Wang, Wei Chen, Weidong Ma, Qiwei Ye, Tie-Yan Liu, all eight in the same order as the bib. NIPS 30 (2017), pp. 3146–3154, the standard proceedings pagination. There is no DOI, which is normal for NIPS 2017.
**Sentence:** "fits a gradient boosted tree model (LightGBM, \citealp{ke2017})". **SUPPORTED.** The source is cited only for the method's identity.
**Form:** \citealp inside the author's own parentheses renders as "(LightGBM, Ke et al. 2017)". This is correct.
**Fix:** none.

## mitchell2019
**Link/metadata: OK.** Crossref 10.1145/3287560.3287596 gives "Model Cards for Model Reporting", Proceedings of the Conference on Fairness, Accountability, and Transparency, pp. 220–229, ACM, 2019-01-29. Authors are Mitchell, Wu, Zaldivar, ... in that order.
**Sentence:** "The reliability card is modelled on model cards". **SUPPORTED.** This is a conceptual attribution to the paper that introduced model cards.
**Form:** \citep. OK.
**Fix:** none.

## qwen2026
**Link/metadata: PARTLY.** The blog "Qwen3.8-Max: A New Bar for Coding and Cowork" exists. Its Alibaba Cloud mirror (alibabacloud.com/blog/603421) is dated **August 3, 2026**, which matches "August 2026". I could not read the qwen.ai/blog?id=qwen3.8 page with curl because it is rendered by JavaScript. The blog is about **Qwen3.8-Max** (2.4T parameters). The mirror's text does not name Qwen3.8-27B, though a web-search summary said the blog announced both Max and 27B open weights. The model card huggingface.co/Qwen/Qwen3.8-27B exists, is Apache-2.0, and describes "Qwen3.8-27B ... Number of Parameters: 27B ... compatible with ... vLLM".
**S1** (figure caption: "Qwen3.8-27B used in PRISM"): **SUPPORTED** by the model card.
**S2** ("A local open-weight language model, Qwen3.8-27B"): **SUPPORTED** by the model card, which lists open Apache-2.0 weights and 27B parameters. The rest of the sentence (offline, one GPU, vLLM) describes PRISM and is not attributed to the source.
**Form:** \citep right after the model name. OK.
**Proposed fix (minor):** The bib title names a different model (Max) from the one cited (27B). Either make the model card the primary entry, for example `title = {{Qwen3.8-27B} model card}`, `howpublished = {Hugging Face, 2026, \url{https://huggingface.co/Qwen/Qwen3.8-27B}}`, keeping the blog as a secondary URL, or leave it as is if the author accepts that the release blog stands for the model family.

## suter2022
**Link/metadata: OK.** Crossref 10.1038/s41597-022-01881-7 gives "The LUMIERE dataset: Longitudinal Glioblastoma MRI with expert RANO evaluation", Scientific Data 9(1), article 768, 2022-12-15. Authors are Suter, Knecht, Valenzuela, Notter, ... in that order.
**S1** (DeepBraTumIA has three labels: necrosis, contrast enhancement and oedema): **SUPPORTED.** The paper says "DeepBraTumIA outputs labels for necrosis, contrast enhancement, and edema." The cavity observation is the authors' own and is not attributed to the source.
**S2** ("616 of its 638 study dates"): **SUPPORTED.** The paper says "a total of 638 study dates and 2487 images" and "The dataset contains 616 expert-rated time points."
**S3** (cohort citation): **SUPPORTED.**
**S4** (approvals and no identifiers): **SUPPORTED.** The paper says "The cantonal ethics committee of Bern approved the studies and waived written informed consent", and under Anonymization: "All imaging data were skull-stripped to prevent identification".
**S5** (Table 1 masks cell, "Automatic masks; DeepBraTumIA used (three labels)"): **SUPPORTED.** The paper says "Automated tumor segmentations were created with DeepBraTumIA and HD-GLIO-AUTO."
**S6** (LUMIERE on figshare, doi:10.6084/m9.figshare.c.5904905): **SUPPORTED.** The paper's data citation is "Figshare, https://doi.org/10.6084/m9.figshare.c.5904905.v1 (2022)".
**Form:** all \citep, each placed on the clause it supports. OK.
**Fix:** none.

## vovk2022book
**Link/metadata: OK.** Crossref 10.1007/978-3-031-06649-8 gives "Algorithmic Learning in a Random World" by Vovk, Gammerman and Shafer, Springer International Publishing, 2022. Library catalogues confirm the 2nd edition, Cham. Crossref has no edition-number field.
**Sentence** ($\hat q$ computed within each group so that the 80% target applies to each group): **SUPPORTED (from the table of contents only).** Part I includes the chapter "Modifications of conformal predictors", which covers Mondrian (group-conditional) conformal predictors, where validity holds within each category. I could not open the chapter text because Springer redirects to a login page. The attribution is standard.
**Form:** \citep. OK.
**Fix:** none. Optionally add the chapter or section number.

## zhang2020
**Link/metadata: OK.** Crossref and PubMed 31471207 give Acad Radiol 2020 Jun;27(6):780–784, "Quantitative Improvement in Brain Tumor MRI Through Structured Reporting (BT-RADS)". The seven authors are Zhang, Weinberg, Hu, Saindane, Mullins, Allen, Hoch, the same order as the bib.
**Sentence** ("reports mentioned bevacizumab and MGMT status more often"): **SUPPORTED.** The abstract says "Post-BT-RADS reports demonstrated greater reporting of history words, including 'Avastin' (7.6% vs. 20.9%, p < 0.001) and 'methylguanine-DNA methyltransferase' (10.9% vs. 31.4%, p < 0.0001)." Avastin is bevacizumab. The study was a single centre (Emory), 211 reports before and 172 after, and the sentence makes no claim beyond that.
**Form:** \citep, placed after the clause it supports. OK.
**Fix:** none.
