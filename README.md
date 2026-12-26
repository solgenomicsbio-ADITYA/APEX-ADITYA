# APEX V1 & ADITYA-1 — Extremophile Reference Benchmark & Discovery Portal

Official open-core repository for **SolGenomics** (`CC-BY-NC-4.0`).

- **Live Interactive Discovery Portal (`ADITYA-1`):** https://huggingface.co
- **Reference Benchmark Dataset (`APEX V1` — `357` Type Strains + `5,000` Stratified Enzymes):** https://huggingface.co
- **License:** Creative Commons Attribution-NonCommercial 4.0 International (`CC-BY-NC-4.0`).

## Architecture & Scientific Summary
- **Type-Strain-Verified Organism Atlas (`n = 357`):** Formally described extremophile type strains across six primary survival regimes (`Hyperthermophile`, `Thermophile`, `Psychrophile`, `Halophile`, `Acidophile`, `Alkaliphile`) with curated optimal growth temperature (`T_opt °C`), `pH_opt`, and salinity (`% NaCl`).
- **Biophysical Adaptation Filters:** Pre-computed hydrophobic core packing fraction (`IVYWREL`) and acidic-to-basic surface residue ratio (`DE/KR`) for rapid candidate triage prior to wet-lab synthesis.
- **Structural-Semantic Search (`ADITYA`):** Uses `ESM-2` protein language model embeddings and `FAISS` vector retrieval to identify remote catalytic homologs in the `< 30%` sequence-identity twilight zone.

## Citation & Usage
Free for academic and non-commercial research under **`CC-BY-NC-4.0`**. For commercial R&D licensing or high-throughput screening access (`ADITYA-2`), see the upgrade options on the live portal.

