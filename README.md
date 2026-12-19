# Diploma

**Development of Lightweight Neural Encoding of Sparse EEG Signals for Efficient Representation and Reconstruction**

This is the shared workspace for the EEG diploma project. The project compares lightweight neural reconstruction of artificially masked EEG samples with linear interpolation and evaluates reconstruction accuracy and encoding efficiency.

| Material | Where to find it |
| --- | --- |
| Live Lab 1 report, diploma outline, Chapter 1 notes, and prompt log | [Working Google Doc](https://docs.google.com/document/d/1ehrAYaSyI3NYFJ8N1XElbJNhfu2KGjoUf9pL_lOBOMI/edit) |
| Offline copy of the Lab 1 working report | [PDF snapshot](Lab1_Kapysh_Kuantayev.pdf) |
| Source papers and dataset | [Research materials](RESEARCH.md) |
| Shared instructions for both assistants | [AGENTS.md](AGENTS.md) and [CLAUDE.md](CLAUDE.md) |

## Working together

Continue drafting and editing in the live Google Doc. Use this repository for shared research materials, method decisions, and experiment code as it is developed. The PDF is a snapshot for offline reference. If it differs from Google Docs, use the live version.

For repository changes, open your local checkout in Codex or Claude Code. Pull from `main` before starting, make changes on a branch, and open a pull request when ready to share. Record decisions in the repository so both assistants can pick them up. For work in Claude chat, start with this README and provide the relevant files or connect the repository if your Claude plan supports it.

## Decisions before the first experiment

- Choose the raw or preprocessed OpenNeuro release as the unmasked reference and record the choice.
- Specify the participant-level split, gap lengths, masking patterns, and evaluation metrics before training.
- Set the target hardware and define what counts as lightweight using code size, runtime, or both.
- Evaluate the neural method and linear interpolation on the same artificially masked samples. Report reconstruction error inside the gaps and record the cost of transmitting any side information.
