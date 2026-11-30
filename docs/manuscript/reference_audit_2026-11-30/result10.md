# Reference audit, group 10

Sources: Crossref API (all journal DOIs), DataCite API (10.7937/7K9K-3C83), TCIA collection page, JMLR paper page, btrads.com/resources and the PDFs it links, PMC full text of Fields 2024 (PMC11294954), Valerio 2025 abstract (uniba repository record) and the authors' GitHub repository. I could not get the Valerio 2025 full text: ScienceDirect returned 403 / "Content Blocked", Europe PMC lists it as subscription only, and the Elsevier TDM API needs a key.

---

## btradsweb

**Link/metadata: OK.** https://btrads.com resolves (Emory BT-RADS site). The Resources page links `BT-RADS-followup-template-v1_03_full-pick-lists.pdf` and `..._short-sample.pdf` (template v1.03). The category guide, `BT-RADS-quick-reference-categories-2018_02_01.pdf`, is headed "Post-treatment tumor categorization scheme version 1.01 - 8/1/2017" (guide v1.01). The version numbers in the entry are correct. A corporate author with year 2026 and an access date is acceptable for a website.

**Sentence 1:** "Like the BT-RADS follow-up template, the page starts from the history and timing." **SUPPORTED.** The template opens with "CLINICAL INDICATION: [imported history] / Tumor Type & Mutations / Surgical History: [fill-in:last surgery date] / Radiation History: [fill-in:radiation completion date] / Relevant Medications", followed by TECHNIQUE and COMPARISON. One nuance: the template records dates, not intervals. "History and timing" is a fair paraphrase.

**Sentence 2:** "The page carries the timing, comparison and change elements of the BT-RADS follow-up template [btradsweb, weinberg2018] ... It leaves out the BT-RADS category and its management recommendation." **SUPPORTED for btradsweb.**
- Comparison: the template has "COMPARISON: [<None.>]".
- Change: the pick lists include "No change / Increasing / Decreasing" for FLAIR and enhancement, plus "New FLAIR" and "New Enhancement".
- Category: the IMPRESSION contains "(Category: BT-2)".
- Management: the category guide has a column "Associated management recommendation" with entries such as "Continued follow-up, no change", "Decreased time interval of follow-up" and "Consider change in management".

weinberg2018 and gore2019 belong to other groups and were not checked here.

**Citation form: OK.** Both uses are \citep and attach to the clause about the template.

**Fix:** none.

---

## fields2024

**Link/metadata: OK, with one minor point.** Crossref: Fields BKK, Calabrese E, Mongan J, Cha S, Hess CP, Sugrue LP, Chang SM, Luks TL, Villanueva-Meyer JE, Rauschecker AM, Rudie JD (11 authors, same order); Radiol Artif Intell 6(4):e230182, 2024 (issued 2024-07-01). Everything matches. The only difference is capitalisation: the official title is "The University of California San Francisco Adult Longitudinal Post-Treatment Diffuse Glioma MRI Dataset" (title case), but the braces in the bib entry force lower case. This is cosmetic, and journal style may want sentence case anyway.

**S1:** "UCSF-ALPTDG supplies two consecutive scans per patient [fields2024], of which only the second is labelled." **PARTLY.**
- The first half is supported: "Two consecutive posttreatment scans were included for each patient, for a total of 596 scans." Also: "298 patients ... with two consecutive imaging time points".
- The paper does not say that only the second scan is labelled. It provides per-patient clinical data that include "days from first scan to progression (based on expert multidisciplinary consensus ...)", and its voxelwise labels cover both time points. "Only the second is labelled" is how PRISM uses the data. Because it follows the citation inside the same sentence, it reads as a property of the dataset.
- Proposed wording: "UCSF-ALPTDG supplies two consecutive scans per patient \citep{fields2024}; PRISM labels only the second." Alternatively, keep the clause and say which label is meant, for example "...of which only the second is assigned a progression label here." Check this against the LOCKED.md wording first.

**S2:** "At MU-Glioma-Post and UCSF-ALPTDG, they mark the same four regions [mahmoud2025, fields2024]." **SUPPORTED.**
- Fields: "The four subregions consisted of enhancing tissue (ET), surrounding nonenhancing FLAIR hyperintensity (SNFH), nonenhancing tumor core (NETC), and resection cavity (RC)."
- MU, from the TCIA page: "four distinct labels ... Label 1: Non-enhancing Tumor Core (NETC) ... Label 2: Surrounding Non-enhancing FLAIR Hyperintensity (SNFH) ..."

**S3:** "PRISM is developed on MU-Glioma-Post ... and tested without retraining on LUMIERE and UCSF-ALPTDG [fields2024]." **SUPPORTED.** fields2024 is cited only to identify the dataset.

**S4:** "The data were collected under the approvals of the original studies ... and contain no identifiers." **SUPPORTED for UCSF.** "undertaken with approval from the UCSF Institutional Review Board; a waiver for informed consent was granted"; "This expertly annotated, anonymized dataset".

**S5:** "UCSF-ALPTDG is available from its provider (https://imagingdatasets.ucsf.edu/dataset/2) under a data use agreement." **SUPPORTED.** "readily available for public, noncommercial use after agreeing to a data use agreement (https://imagingdatasets.ucsf.edu/dataset/2)". You could add "for noncommercial use", but it is not required.

**Citation form: OK.** All uses are \citep.

**Fix:** reword S1 so that "only the second is labelled" is attributed to PRISM's use of the data, not to the dataset.

---

## isensee2021

**Link/metadata: OK.** Crossref: Isensee F, Jaeger PF, Kohl SAA, Petersen J, Maier-Hein KH; Nature Methods 18(2):203-211. It was published online on 2020-12-07 in the February 2021 issue, so 2021 is correct. One cosmetic point: the official title starts "nnU-Net: a self-configuring method..." with a lower-case "a", and the braces force "A".

**Sentence:** "This model is an ensemble of nnU-Net [isensee2021], MedNeXt and Swin UNETR networks ..." **SUPPORTED.** Here isensee2021 is cited only for nnU-Net.

**Citation form: OK.** \citep sits next to "nnU-Net".

**Fix:** none (optionally lower-case "a").

---

## louis2021

**Link/metadata: OK.** Crossref: Louis DN, Perry A, Wesseling P, Brat DJ, Cree IA, Figarella-Branger D, Hawkins C, Ng HK, Pfister SM, Reifenberger G, Soffietti R, von Deimling A, Ellison DW; Neuro-Oncology 23(8):1231-1251, 2021. The first six authors match and "others" covers the rest. Title, volume, issue and pages match.

**Sentence:** "In all three, the primary population was grade 4 glioma [louis2021], as recorded by each dataset." **SUPPORTED.** louis2021 is cited as the source of the grading terminology. The WHO 2021 summary sets out the CNS WHO grading and the changes it introduced: "the fifth edition establishes some different approaches to both CNS tumor nomenclature and grading". The cohort composition is a separate matter, covered by "as recorded by each dataset".

**Citation form: OK.**

**Fix:** none.

---

## pedregosa2011

**Link/metadata: OK.** On the JMLR page all 16 authors are in the same order, with "12(85):2825−2830, 2011". The `citation_issue` meta tag is 85. The URL resolves.

**Sentence:** "Each model is fitted with scikit-learn." **SUPPORTED.** This is a software citation.

**Citation form: OK.**

**Fix:** none.

---

## saporta2022

**Link/metadata: OK.** Crossref: Saporta A, Gui X, Agrawal A, Pareek A, Truong SQH, Nguyen CDT, Ngo V-D, Seekins J, Blankenberg FG, Ng AY, Lungren MP, Rajpurkar P (12 authors, same order); Nat Mach Intell 4(10):867-878, 2022.

**Sentence:** "In chest radiographs, saliency maps drawn after the fact localise abnormalities poorly [arun2021, saporta2022] and can be insensitive to the model's own weights [arun2021]." **SUPPORTED for saporta2022.**
- Abstract: "we quantitatively evaluate seven saliency methods, including Grad-CAM ... all seven performed significantly worse compared with the human benchmark"; "the gap ... was largest for pathologies that were smaller in size and had shapes that were more complex".
- "Poorly" is a fair summary of "significantly worse than the human benchmark".
- saporta2022 is correctly not cited for the weight-insensitivity clause.

**Citation form: OK.** Each citation is placed on its own clause.

**Fix:** none.

---

## valerio2025

**Link/metadata: OK.** Crossref: Valerio AG, Trufanova K, de Benedictis S, Vessio G, Castellano G; Comput Methods Programs Biomed 270:108922 (article number), issued October 2025. Everything matches. The GitHub README cites an earlier SSRN preprint (10.2139/ssrn.4974224) with a different author order (Castellano first). The bib entry correctly uses the journal version.

**S1:** "Language models now draft radiology reports from automated segmentations and measurements of brain tumours [valerio2025, herasrivera2026]." **SUPPORTED.**
- Abstract: "integrating state-of-the-art semantic segmentation models with atlas-based mapping and Large Language Models (LLMs) to produce comprehensive, human-readable medical reports"; "specifically tested for brain tumor detection in glioma".
- The repository's example JSON input to the LLM holds quantities: "Percentage_of_Tumor": 39.13, "Percentage_of_Region_Affected": 12.76, and Dice and Hausdorff values. "Measurements" is therefore fair.

**S2 (Table "PRISM compared with earlier systems", row valerio2025):** "Report from segmentations; Written report Yes; Checked report No; Local Yes."
- *Report from segmentations, Written report Yes:* **SUPPORTED** (abstract).
- *Checked report No:* **SUPPORTED, with care.**
  - What the paper has is preventive: "Our anti-hallucination design, which combines structured JSON with prompt constraints".
  - Its evaluation metrics are "lexical diversity, readability, coherence, and information coverage". In the code, coverage is an aggregate embedding or token-overlap score (`coverage_embedding_based`, `coverage_token_based`), not a per-report check of the stated values against the inputs.
  - "No" is therefore defensible, provided the table note defines "checked report" as a per-report check of values against the source. Make sure the note says this.
- *Local Yes:* **COULD NOT VERIFY (possibly wrong).**
  - The full text was not accessible.
  - The repository contains both routes. `get_explanations` loads Hugging Face models locally (`AutoModelForCausalLM.from_pretrained(...).to(device)`). `get_explanations_via_groq` uses the cloud API: "LLM inference provided by Groq API", `client = Groq(api_key=...)`.
  - The glioma `src/report_generator.py` defines `llms = ['groq_llama', 'groq_mixtral', 'groq_gemma']` and imports `get_explanations_via_groq`.
  - The README, however, says "LLM prompting was carried out on ... Apple M2 Max", and the MS-lesion notebooks come in both "Local" and non-local variants.
  - Check the Methods section of the published paper. If the reported glioma results came from the Groq API, change the entry to "No" or "Both" (local optional), or "n/r".

**Citation form: OK.** \citep is used in running text, and \citet in the table's System column, where the author name is the row label. That is appropriate.

**Fix:** check "Local: Yes" against the paper's Methods (the code shows the glioma report generator calling the Groq cloud API). Keep "Checked report: No" only if the table note defines it as per-report value verification.

---

## yaseen2025tcia

**Link/metadata: minor mismatches.** DataCite for 10.7937/7K9K-3C83: title "University of Missouri Post-operative Glioma Dataset", publisher The Cancer Imaging Archive, 2025, 11 creators in the same order. The DOI resolves to https://www.cancerimagingarchive.net/collection/mu-glioma-post/.
- Initials: DataCite has "Layfield, Lester J." and "Tahon, Nourel Hoda M.", while the bib has "Layfield, L." and "Tahon, N.". The required TCIA citation is "Layfield, L. J." and "Tahon, N. H. M.".
- The required TCIA citation reads: "University of Missouri Post-operative Glioma Dataset (MU-Glioma-Post) (Version 1) [Data set]. The Cancer Imaging Archive." The bib leaves out "(Version 1)". TCIA asks for the version.
- "Porgorzelski" is spelled this way in the official record, so the bib is faithful.

**S1:** "PRISM is developed on MU-Glioma-Post (MU) [mahmoud2025, yaseen2025tcia] ..." **SUPPORTED.** The citation identifies the dataset.

**S2:** "MU-Glioma-Post is available from The Cancer Imaging Archive [yaseen2025tcia]." **SUPPORTED.** The TCIA collection page shows "Data Citation Required ... CC BY 4.0", 203 subjects.

**Citation form: OK.**

**Fix:** use the initials "Layfield, L. J." and "Tahon, N. H. M.", and add "(Version 1)", for example title = {University of Missouri Post-operative Glioma Dataset (MU-Glioma-Post) (Version 1)}.
