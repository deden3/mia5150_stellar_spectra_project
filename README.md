# Stellar spectra as language

Read the project documentation in this order:

1. [README_DATA.md](README_DATA.md) — Download the source spectra, describes EDA, create
   `X.npy` and `y.npy`, and prepare the shared datasets and splits for all models.
2. [README_MLP.md](README_MLP.md) — Selected MLP results, environment setup,
   training instructions, saved artifacts, and model contamination comparisons.
3. [README_TRANSFORMER.md](README_TRANSFORMER.md) — Supervised Transformer Regressor (STR) results, reproduction
   setup, autoencoder training, and evaluation of learned spectral representations.
4. [README_LLM.md](README_LLM.md) — Selected frozen-LLM results and links to its
   configuration, checkpoint, and recorded metrics.

This snapshot includes source code, selected checkpoints, and recorded metrics.
Use the data guide to rebuild the prepared arrays. Exact comparisons to
archived runs may require their original split or prediction files.
