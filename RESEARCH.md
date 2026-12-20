# Research materials

## Dataset

The working report cites **OpenNeuro ds004504 v1.0.2**. It contains eyes-closed resting EEG from 88 participants across three groups. Download the chosen release from OpenNeuro, then record the precise release and preprocessing choice with each experiment. The repository stores the source link for the recordings. [Dataset release](https://doi.org/10.18112/openneuro.ds004504.v1.0.2) and [Upstream dataset README](https://github.com/OpenNeuroDatasets/ds004504)

## Q2 literature map

Use rows 1–8 below for the final table. Rows 3, 4 and 7 follow P3b. The original P3 reply stays in the appendix as a record of what the model suggested. For each row, compare the problem, method, setup and result with the abstract. Check that the open question really is unanswered there. Keep a note of the passage and your decision.

| Ref. | Paper | Read | Record |
| --- | --- | --- | --- |
| 1 | Missing Data Gap Imputation Methods in Electroencephalogram (EEG) Signals: A Systematic Scoping Review | [Article](https://www.mdpi.com/1424-8220/26/8/2431) | [DOI](https://doi.org/10.3390/s26082431) |
| 2 | TASTE: Trait-like and State-like Two-stream Framework for EEG Imputation | [Abstract](https://pubmed.ncbi.nlm.nih.gov/42636120/) | [DOI](https://doi.org/10.1109/JBHI.2026.3726783) |
| 3 | Gate Control Mechanisms of Autoencoders for EEG Signal Reconstruction | [Repo PDF](03_Gated_autoencoder.pdf) | [DOI](https://doi.org/10.3390/s25113389) |
| 4 | Compressive Sensing of Multichannel Electroencephalogram Signals Based on Nonlocal Low-Rank and Cosparse Priors | [Repo PDF](04_Multichannel_reconstruction.pdf) | [DOI](https://doi.org/10.3390/mca29060115) |
| 5 | TFANet: A Time-Frequency Aware Network With Joint Entropy Coding for High-Ratio EEG Compression | [Abstract](https://pubmed.ncbi.nlm.nih.gov/40674203/) | [DOI](https://doi.org/10.1109/TBME.2025.3590270) |
| 6 | A Dataset of Scalp EEG Recordings of Alzheimer’s Disease, Frontotemporal Dementia and Healthy Subjects from Routine EEG | [Article](https://www.mdpi.com/2306-5729/8/6/95) | [DOI](https://doi.org/10.3390/data8060095) |
| 7 | Quantitative Electroencephalography Markers for an Accurate Diagnosis of Frontotemporal Dementia: A Spectral Power Ratio Approach | [Repo PDF](07_FTD_power_ratios.pdf) | [DOI](https://doi.org/10.3390/medicina59122155) |
| 8 | Data leakage in deep learning studies of translational EEG | [Article](https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2024.1373515/full) | [DOI](https://doi.org/10.3389/fnins.2024.1373515) |

### How to check a row

In the shared working notes, record the reference number, field, abstract sentence or page, decision (keep, correct or unresolved) and reason. For example, check the target of reconstruction in row 3. A result about restoring an electrode cannot establish the error for a missing time interval. If a claim needs evidence beyond the abstract, check the full text or narrow the claim.

### Suggested themes for the pair to investigate

- **Time gaps (1–2).** Which gap lengths and interpolation baselines did the authors actually test?
- **Representation and reconstruction (3–5).** What measurements does the decoder receive, and how much information must it store or transmit?
- **Cohort and evaluation (6–8).** What evidence supports the frequency bands and participant split? Does any study report reconstruction quality by group?

Use these as questions while reading. Write a gap only after checking which comparisons the studies leave open.

## Additional Chapter 1 sources

| Ref. | Paper | Read | Record |
| --- | --- | --- | --- |
| 9 | SRI-EEG: State-Based Recurrent Imputation for EEG Artifact Correction | [Abstract](https://pubmed.ncbi.nlm.nih.gov/35669387/) | [DOI](https://doi.org/10.3389/fncom.2022.803384) |
| 10 | Reconstructing signal during brain stimulation with Stim-BERT: a self-supervised learning model trained on millions of iEEG files | [Abstract](https://pubmed.ncbi.nlm.nih.gov/40040930/) | [DOI](https://doi.org/10.3389/frai.2025.1502504) |
| 11 | Virtual EEG-electrodes: Convolutional neural networks as a method for upsampling or restoring channels | [Abstract](https://pubmed.ncbi.nlm.nih.gov/33711358/) | [DOI](https://doi.org/10.1016/j.jneumeth.2021.109126) |
| 12 | Introducing Region Based Pooling for handling a varied number of EEG channels for deep learning models | [Abstract](https://pubmed.ncbi.nlm.nih.gov/38351907/) | [DOI](https://doi.org/10.3389/fninf.2023.1272791) |
| 13 | Fast reconstruction of EEG signal compression sensing based on deep learning | [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC11322179/) | [DOI](https://doi.org/10.1038/s41598-024-55334-9) |
| 14 | hvEEGNet: a novel deep learning model for high-fidelity EEG reconstruction | [Abstract](https://pubmed.ncbi.nlm.nih.gov/39759760/) | [DOI](https://doi.org/10.3389/fninf.2024.1459970) |
| 15 | Low-Power Lossless Data Compression for Wireless Brain Electrophysiology | [Repo PDF](15_Low_power_compression.pdf) | [DOI](https://doi.org/10.3390/s22103676) |
| 16 | A Personalized Compression Method for Steady-State Visual Evoked Potential EEG Signals | [Repo PDF](16_Personalized_compression.pdf) | [DOI](https://doi.org/10.3390/info13040186) |

The five repository PDFs retain their publisher attribution and [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). Their abstracts are on the first page of each file. The other entries link to a published article or abstract and its DOI. A link in this index does not count as a personal reading check.
