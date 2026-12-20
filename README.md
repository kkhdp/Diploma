# Diploma

**Development of Lightweight Neural Encoding of Sparse EEG Signals for Efficient Representation and Reconstruction**

We will test when a small encoder–decoder can recover missing EEG time samples more accurately than linear interpolation. Both methods will see the same gaps on the same held-out participants. We will compare waveform error, band power and the cost of encoding and reconstruction.

## Assignment 1

**Start with the [task board](TASKS.md)** for the current status and next steps. Use the [assignment checklist](ASSIGNMENT.md) to check the report against the course brief. The immediate deliverable is the report. Model training comes later.

| Material | Where to find it |
| --- | --- |
| Current report | Open the Google Doc shared directly with the pair. Search Drive for `Assi#1_Kapysh_Kuantayev_IIoT2402`. |
| Earlier working copy | [PDF snapshot](Lab1_Kapysh_Kuantayev.pdf) predates the Q4 pilot and the Q6–Q8 discussion drafts. |
| Source papers and dataset | [Research materials](RESEARCH.md) |
| Shared instructions for both assistants | [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md) |

## Working together

Edit the live Google Doc. It takes precedence over the PDF. If the report is missing from Drive, ask your partner to share it directly. GitHub access and Google Docs access are separate. Keep the editable link, individual responses and course materials out of public commits.

For repository changes, open your local checkout in Codex or Claude Code. Pull from `main` before starting, make changes on a branch, and open a pull request when ready to share. Record decisions in the repository so both assistants can pick them up. For work in Claude chat, start with this README and provide the relevant files or connect the repository if your Claude plan supports it.

## Decisions before the first experiment

- Choose the raw or preprocessed OpenNeuro release as the unmasked reference and record the choice.
- Specify the participant-level split, gap lengths, masking patterns, and evaluation metrics before training.
- Set the target hardware and define what counts as lightweight using code size, runtime, or both.
- Evaluate the neural method and linear interpolation on the same artificially masked samples. Report reconstruction error inside the gaps and record the cost of transmitting any side information.
