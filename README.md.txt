# fittingseries-cayley  
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.1234567.svg)](https://doi.org/10.5281/zenodo.1234567)  
*GAP implementation of the algorithmic link between Fitting series of finite solvable groups and local symmetry of Cayley graphs, as described in Li (2026)*

> **This repository provides certified, documented, and tested GAP code for:**
> - Computing the **Fitting series** and **nilpotent length** ℓ(G) of a finite solvable group G (Theorem 3.1);  
> - Verifying the **orbit-transitivity condition** for k-arc-transitivity of Cayley graphs Γ = Cay(G, S) (Theorem 4.1);  
> - Constructing and analyzing Cayley graphs arising from minimal normal subgroups — including the Heawood graph and C₃×C₈ examples (Section 6).

## 🔧 Installation & Requirements  
- **GAP version**: ≥ 4.12 (tested on 4.13)  
- **No external packages required** — pure GAP kernel (no `grape`, `orb`, or `genus` needed).  
- Clone and load:  
  ```bash
  git clone https://github.com/yourname/fittingseries-cayley.git
  cd fittingseries-cayley


AddToLibrary("src");
LoadPackage("gap"); # ensures core loaded
Read("src/fitting-series.g");
Read("src/cayley-symmetry.g");



