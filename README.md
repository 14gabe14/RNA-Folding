# RNA Folding with Protenix MSA

This project adapts the open-source **Protenix** inference workflow for RNA folding by enabling and supplying RNA multiple sequence alignments (MSAs). The main implementation is in [`protenix-msa.ipynb`](protenix-msa.ipynb).

## What was explored

- Enabled RNA MSA processing in Protenix and prepared precomputed MSA inputs for inference.
- Evaluated several prediction-ranking strategies, including DFIRE-based scoring.
- Compared open-source RNA folding approaches, including DrFold and Protenix.

Protenix was selected because it produced better results in most observed cases. The notebook retains configurable ranking options so the chosen selection strategy can be reproduced or compared with alternatives.

## Usage

Open the notebook and set the local or Kaggle paths, model checkpoint, input data, and MSA directory in its configuration cells before running inference.
