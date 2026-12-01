# Locked text

Wording the author or the PI has approved. It is not changed without the author's explicit approval, not even for
polish or a tone pass. If a later result makes a locked passage wrong, flag it to the author and propose the smallest
edit. `paper/build.sh` runs `scripts/check_locked.py`, which fails the build when a line of the list below is no
longer in `paper/main.tex` (whitespace and line breaks are ignored). To change locked wording with approval, change
it here and in the paper in the same commit.

## Abstract (approved 2026-11-26; numbers updated to PRISM's segmenter 2026-11-27)

```locked
Models for glioma follow-up MRI report high accuracy, but a single area under the curve (AUC) cannot show what drives their predictions. We built a new framework, PRISM (Progression Reading with Independent Scores and Measurements), running on one local computer. It segments each scan with a BraTS 2024 post-treatment model, scores it from image measurements, clinical history and both with three logistic regressions and conformal sets, and uses a local language model to write a checked report of what each score rests on. On MU-Glioma-Post, the combined model reached an AUC of 0.82 in repeated cross validation, and 0.85 on the grade 4 patients of an earlier study's held-out set, against 0.80 reported. Unlike most earlier models, PRISM was tested without retraining at two other centres, reaching 0.79 at LUMIERE and 0.81 at UCSF-ALPTDG, against a pooled AUC of 0.81 for earlier models tested at another centre.
```

## Sentences and phrases

Source of each item: the PI's marked copy of 2026-11-23 (commit 28e245b), the evaluation wording kept in 12f83d1, and
the author's approvals of 2026-11-26 and 2026-11-27.

```locked
\item PRISM separates imaging and clinical-history scores, each reported with its uncertainty.
\item PRISM provides an evaluation of what each score adds to what the clinician already knows.
\item External validation is performed without retraining.
\item Report is generated with deterministic verification.
The remainder of this paper is organized as follows.
We used three publicly available cohorts of patients followed with MRI after treatment for glioma.
PRISM is developed on
In this paper, we present PRISM (Progression Reading with Independent Scores and Measurements), a new system for glioma follow-up MRI that runs on one local computer.
PRISM works from conventional MRI and the clinical record, both part of every
\caption{\textbf{The workflow of PRISM.}
averaged over the five repeats, because a single split of a small cohort gives an estimate with a wide error
In a meta-analysis of 31 studies separating true progression from pseudoprogression in glioblastoma, seven external test cohorts gave a pooled AUC of 0.81, against 0.91 for internal test cohorts \citep{zhang2026meta}.
The published radiomics study on MU-Glioma-Post scored its model on one held-out set of 30 patients \citep{christodoulou2026,christodoulou2026code}. We recreated that set from the study's published code, fitted PRISM's models and the radiomics model (with its authors' code, on the supplied masks) on the other patients, and scored them on the set's grade 4 patients. The AUC on one small held-out set depends strongly on which patients are drawn, so the combined model was also fitted and scored on 100 random held-out sets of 18 of the 92 grade 4 patients (20\%), drawn as in our earlier re-implementation of that study. That re-implementation fitted a LightGBM model, tuned with Optuna and Platt-calibrated, on the 256 radiomic features of the current scan that best separated the outcomes on their own in each training set, with PRISM's label. To compare with models developed at the centre where they are tested, PRISM's three models were also trained within LUMIERE and within UCSF-ALPTDG by five repeats of fivefold cross validation grouped by patient, and fine-tuned by refitting on all MU training scans together with the training folds of that centre. These analyses are exploratory.
Table~\ref{tab:lit} sets PRISM beside earlier models (exploratory). On the held-out set of the published radiomics study \citep{christodoulou2026,christodoulou2026code}, PRISM's combined model reached an AUC of 0.85 on the set's 13 grade 4 patients (29 evaluation scans). That study reported 0.80 for its own model with its own label; rerun with its authors' code on PRISM's label and the supplied masks, the same model reached 0.59. Because an AUC from so few patients depends on which patients are drawn, we repeated this design on 100 random held-out sets of 18 patients: PRISM's combined model averaged 0.84 and our earlier re-implementation of the radiomics model 0.63.
Without retraining, the combined model was close to earlier models tested at another institution, with 0.79 at LUMIERE and 0.81 at UCSF-ALPTDG against a pooled 0.81 for separating true progression from pseudoprogression \citep{zhang2026meta}. Fine-tuning on each centre's scans changed it little (0.80 at LUMIERE, 0.82 at UCSF-ALPTDG). Trained at UCSF-ALPTDG itself, it reached 0.87, close to the pooled 0.91 of earlier models tested at the institution that developed them. At LUMIERE, the model fitted on MU did as well as one trained there (0.79 against 0.76).
At MU-Glioma-Post, the combined model reached an AUC of 0.82 in repeated cross validation. A radiomics model published on this cohort reported 0.80 on one held-out set of 30 patients \citep{christodoulou2026,christodoulou2026code}. On that same held-out set, PRISM reached 0.85, and the published model, rerun with its authors' code on our label, 0.59. Because one small held-out set gives an unstable AUC, we also repeated this design on 100 random held-out sets, where PRISM averaged 0.84 and reached up to 1.00.
The combined model reached 0.79 at LUMIERE and 0.81 at UCSF-ALPTDG, close to the pooled AUC of 0.81 for earlier models separating true progression from pseudoprogression at another institution \citep{zhang2026meta}. Trained at UCSF-ALPTDG itself, it reached 0.87, close to the pooled 0.91 of earlier models tested where they were developed.
All reports for held-out scans passed the checker, and both programs were tested with 24 types of planted error.
All evaluation reports passed the checker (Figure~\ref{fig:5} shows one).
PRISM's combined model ranked scans with an AUC of 0.82 at MU and held that level without retraining at both external centres, with 0.79 at LUMIERE and 0.81 at UCSF-ALPTDG. Splitting each score into its inputs showed what this ranking rests on: the treatment course and the image measurements each made up about two fifths of the combined score. The results held with PRISM's own segmenter, the conformal sets kept their 80\% coverage in every cohort, and every report passed the checker.
\subsection{Treatment history and images carry the combined score in near-equal parts}
\subsection{The combined score's sets held their coverage}
```

## PI's Figure 1 requests (marked copy 2026-11-23, items 22, 25, 28, 29; restored 2026-11-27; revised by her marked copy of
## 2026-11-27: Figure 1 split into Figures 1, 3, 4 and 5, overview without figure references, 'writing', 'system PRISM is', 'b,a')

```locked
PRISM reads each follow-up MRI scan of a patient treated for glioma and returns three scores of progression with a written report. Section~\ref{sec:2.1} describes the cohorts and the label. Section~\ref{sec:2.2} describes PRISM's segmenter and its six stages. Section~\ref{sec:2.3} describes how PRISM was developed on MU-Glioma-Post and tested without retraining on LUMIERE and UCSF-ALPTDG.
The task was to distinguish the scan at which progression was documented from scans without progression (Figure~\ref{fig:patient}).
On MU, every model was evaluated by five repeats of fivefold cross validation grouped by patient (Figure~\ref{fig:evaluation}).
\paragraph*{Segmentation (Stage 1).}
\paragraph*{Measurements (Stage 2).}
\paragraph*{Models (Stage 3).}
\paragraph*{Evidence (Stage 4).}
\paragraph*{Record (Stage 5).}
\paragraph*{Report and checks (Stage 6).}
\item A new local system PRISM is developed, which segments
Yongjie Jessica Zhang\textsuperscript{b,a}
PRISM was developed on MU-Glioma-Post and tested without retraining at LUMIERE and UCSF-ALPTDG.
(1) Segmentation: PRISM's
\caption{\textbf{Scan timing by cohort and outcome.}
We presented PRISM, a system for glioma follow-up MRI that runs on one local computer, keeps an imaging score and a
more diverse scans from
One MU-Glioma-Post patient's scans after radiotherapy, by weeks after its end, with the enhancing tumour outlined by PRISM's segmenter (solid orange) and by the supplied mask (dashed blue); volumes are the segmenter's, with the supplied mask's in brackets. The progression scan, at 40.9 weeks, is the first on or after documented progression.
\textbf{Scan timing by cohort and outcome.} Left, the time of each evaluation scan: at MU-Glioma-Post in weeks after the end of radiotherapy (first 12 weeks shaded); at LUMIERE and UCSF-ALPTDG, which record no end of radiotherapy, in weeks after surgery. Right, weeks since the previous scan. Filled points, progression; open, no progression; bar, median. Scans beyond an axis are drawn at its edge and counted. The left column omits three MU scans taken before the end of radiotherapy and one UCSF scan with no surgery date.
\textbf{The workflow of PRISM.} PRISM at one follow-up scan, in six stages. (1) Segmentation: PRISM's segmenter outlines the tumour on the current and previous scans. (2) Measurements: 22 tumour measurements and the clinical-history inputs. (3) Models: the imaging, clinical-history and combined scores. (4) Evidence: conformal sets, the agreement statement and the reliability card. (5) Record: every value with its source. (6) Report and checks: a local language model writes the report, which a checker and a verifier test.
\textbf{Performance at the development centre and at two external centres.} (a)--(c) Left, ROC curves of PRISM's three models and the time-and-enhancement model (dashed), with 95\% bands; at MU the curves are averaged over the five repeats of cross validation. Middle, AUCs with 95\% CIs, including the combined model on the supplied masks, log enhancing volume alone and, at MU, the published radiomics model. Right, each model's gain over the time-and-enhancement model with its paired 95\% CI. \textdagger\ At UCSF-ALPTDG the time-and-enhancement model (open square) uses an estimated window. The dashed grey line marks chance.
\textbf{PRISM beside earlier models.} AUC of PRISM's combined model (PRISM's segmenter) by how it was fitted, beside the pooled AUCs of a meta-analysis of models separating true progression from pseudoprogression in glioblastoma (seven external test cohorts) \citep{zhang2026meta} and the published radiomics model on MU-Glioma-Post \citep{christodoulou2026}. Intervals are 95\% CIs. The radiomics study used its own label; the rerun uses PRISM's label and the supplied masks. Exploratory.
PRISM's three models at MU-Glioma-Post. (a) Each group's share of a scan's score, median and IQR over scans. (b) The fall in AUC when the group is left out, with paired 95\% CIs. Each model shows only the groups it uses.
\textbf{Segmenters against the supplied masks.} Median Dice [IQR] of each segmenter's enhancing tumour (ET) and whole tumour (WT) against the supplied masks, over every scan with a defined Dice, and the paired AUC difference of each score, segmenter minus supplied masks, with 95\% CIs. The combined model is the reduced combined model at every centre. Swin UNETR supplies 22 measurements (no cavity), and the BraTS 2024 model all 27 in this comparison. At LUMIERE the supplied masks have no separate cavity, and at UCSF-ALPTDG the time-and-enhancement model uses the approximated window. BraTS 2024 Dice is over the scans it was run on (every scan of the evaluated patients).
\textbf{Coverage within groups of comparable scans.} Coverage of the combined score's 80\% conformal sets, ordinary and group-conditional, overall, by outcome and in each group of time window and enhancement state with at least 9 evaluation scans, with 95\% CIs. The dashed line marks 80\%. LUMIERE's groups differ by enhancement state only.
\textbf{Four patients' follow-up as PRISM records it.} Each strip is one MU-Glioma-Post patient: the same axial T1c slice (most enhancing tumour) at each evaluation scan, with the enhancing tumour outlined by PRISM's segmenter (solid orange) and the supplied mask (dashed blue), and the weeks after radiotherapy and between scans. Under each scan are the three scores (shade follows the score), the combined score's 80\% conformal set and whether the two models agree. Scores are out of fold, from the first repeat of cross validation. Among grade 4 patients with at least three evaluation scans, each strip is the first in identifier order who (a) progressed or (b) did not, with the models agreeing at every scan; (c) progressed with the models disagreeing at the progression scan; or (d) did not progress with the models disagreeing at one scan or more.
\textbf{The report PRISM writes.} The report for the progression scan of patient (a) in Figure~\ref{fig:cases}, who was not used to develop the prompt; the checker accepted it. Every value comes from the scan's record.
\textbf{Reports passing the checker, by local language model.} Of the 406 evaluation reports at the three centres (supplied masks, earlier prompt), the number that passed the checker for each of seven local language models given the same prompt: Qwen3.5 2B, 4B, 9B and 35B-A3B \citep{qwen2026b}, Gemma-4 E4B and 31B \citep{gemma2026}, and Qwen3.8-27B, used in PRISM \citep{qwen2026}. Dark bars, at least 95\% passed in every cohort; the second column gives the size of each model's weights.
```
