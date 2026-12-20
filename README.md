# Cybernetic Quantum Gauge Spacetime (CQGS) — Version 2.0

**DOI:** [10.5281/zenodo.25403047](https://doi.org/10.5281/zenodo.25403047)  
**License:** MIT (Source Code) / CC-BY-4.0 (Preprint & Documentation)

---

## Overview

Reconciling General Relativity (the macrocosmos) with Quantum Field Theory (the microcosmos) remains a central open problem in theoretical physics. This repository presents **Cybernetic Quantum Gauge Spacetime (CQGS, v2.0)**, a conceptual and computationally tractable synthesis model combining discrete quantum gravity (Causal Sets, Emergent Spacetime, Ollivier–Ricci curvature) and gauge-covariant $U(1)$ lattice gauge theory (Wilson loops) with principles of cybernetics and complex systems theory (homeostasis, Markov blankets, and the Free Energy Principle).

Numerical simulations in **Version 2.0** (`02_cybernetic_quantum_spacetime_v2.py`) eliminate circular force-law assumptions and demonstrate:

- **Emergent gravitational potentials without circularity (Module 2a):** A purely local point-mass perturbation ($\Delta I = +0.35$) on nearest-neighbor links in a 3D causal-topological lattice ($N = 6 \times 6 \times 6 = 216$ nodes, 180 relaxation iterations) induces intrinsic geodesic proper-time contraction $\Phi(r) \propto r^{-1.19}$ ($R^2 = 0.7547$), corresponding to an effective attractive force scaling $F(r) \propto r^{-2.19}$ close to Newtonian inverse-square behavior, alongside screened Yukawa decay ($\lambda = 4.90$, $R^2 = 0.7850$) under finite topological damping ($\mu = 0.02$).
- **Singularity-free black hole cores & entanglement monogamy horizons (Module 2b):** Enforcing strict node entanglement capacity bounds ($C_{\max} = 1.5$) saturates internal 8-node core proper-time separation ($\Delta\tau_{\text{core}} \to 0.0000$) above $\rho_{\text{info}} = 0.20$ without curvature divergence, while expanding the effective geodesic distance to exterior shell nodes ($1.85 \to 2.48$) to form a causally isolated Markov-blanket horizon.
- **Gauge-covariant macro–micro coupling (Module 1):** Localized $U(1)$ electromagnetic wave packets ($N = 48$, 120 steps) verified to preserve exact discrete lattice gauge invariance ($\max|\Delta S| < 10^{-15}$) induce bidirectional metric curvature excess ($G_{\text{light}} = 0.7698$ vs. $G_{\text{vac}} = 0.7302$, peak $\Delta G = +0.0396$) before relaxing toward homeostatic equilibrium.
- **Quadratic vacuum dispersion & astrophysical bounds (Module 3):** Low-energy quadratic vacuum dispersion ($\Delta t \propto E^2$) linked phenomenologically via $E_{\text{QG},2} = E_{\text{Planck}} / [(l_0 / l_P) \cdot \sqrt{\beta / \kappa}]$ and calibrated against Fermi-LAT (GRB 090510, $z = 0.903$) and LHAASO (GRB 221009A, $z = 0.151$, $E_{\text{QG},2} > 7.33 \times 10^{11}\text{ GeV}$, $\Delta t = 21.23\text{ s}$ at $10\text{ TeV}$), paired with a non-parametric bootstrap PairView KDE estimator ($n = 2$, $N_{\text{boot}} = 200$).
- **Simplicial Physics-Informed Neural Network (Module 4):** A hybrid PyTorch architecture (`SimplicialSpacetimePINN`) performing non-local 2-simplex (triangle) message passing across causal wedges ($i \to k \to j$) to reconstruct Wilson plaquette flux $T_{ij}$ and Ollivier–Ricci curvature $R_{ij}$ from raw graph states while discovering latent coupling constants ($\kappa = 0.380$, $\beta = 0.750$, $\mu = 0.025$).

---

## Included Files (Release v2.0)

### Core Manuscript & Simulation Code
- `01_Cybernetic_Quantum_Gauge_Spacetime_Updated201226.pdf` — Peer-reviewed English scientific preprint (Revised Version 2.0, including dimensional analysis, equations, simulation figures, and references)
- `02_cybernetic_quantum_spacetime_v2.py` — Executable Python 3.9+ / PyTorch research simulation suite (Modules 1, 2a, 2b, 3, and 4)

### Bilingual Code Documentation & Technical Overviews (EN & DE)
- `03_Cybernetic_Quantum_Gauge_Spacetime_Code_v2.pdf` — Formatted English source code documentation (`02_cybernetic_quantum_spacetime_v2.py`)
- `03_Cybernetic_Quantum_Gauge_Spacetime_Code_v2_DE.pdf` — Formatted German source code documentation (translated docstrings, comments, and console outputs)
- `04_Cybernetic_Quantum_Gauge_Spacetime_Overview_v2.pdf` — Compact English technical & architectural overview, governing equations, and parameter summary
- `04_Cybernetic_Quantum_Gauge_Spacetime_Overview_v2_DE.pdf` — Compact German technical & architectural overview (`Technischer & Architektonischer Überblick`)
- `README.md` — Bilingual project documentation, setup guide, simulation summary, and citation metadata
- `CITATION.cff`, `requirements.txt`, `LICENSE` — Standardized citation metadata, Python dependencies, and dual license (MIT / CC-BY-4.0)

---

## Quick Setup & Execution

To run the simulation suite (`02_cybernetic_quantum_spacetime_v2.py`), ensure you have **Python 3.9+** installed:

```bash
# Optional: Create and activate a virtual environment
python -m venv cqgs_env
source cqgs_env/bin/activate  # On Windows: cqgs_env\Scripts\activate

# Install core dependencies (numpy, scipy) and optional modules (torch, astropy)
pip install numpy scipy torch astropy

# Run the complete research simulation suite
python 02_cybernetic_quantum_spacetime_v2.py
```

### Dependency Notes
- **Required (`numpy`, `scipy`):** Executes Modules 1, 2a, 2b, and 3 standalone (numerical integration via `scipy.integrate.quad`, nonlinear curve fitting via `curve_fit`, Dijkstra shortest paths via `shortest_path`, and Gaussian KDE via `gaussian_kde`).
- **Optional (`torch`):** Enables GPU/CPU training of `SimplicialSpacetimePINN` in Module 4.
- **Optional (`astropy`):** Enables direct parsing of empirical Fermi-LAT `.fits` photon event tables (`grb090510_PH00.fits`) in Module 3; if no local FITS file is present, the script automatically executes a calibrated synthetic GRB 090510 benchmark.

---

## Citation

If you use the preprint, mathematical framework, or simulation code in your research, please cite this Zenodo deposit as follows:

### APA / Text
> Gomez Ponce, D.-J. (2026). *Cybernetic Quantum Gauge Spacetime (CQGS): A Systems-Theoretic Approach to Emergent Gravity and Micro–Macro Unification (Version 2.0)*. Zenodo. https://doi.org/10.5281/zenodo.25403047

### BibTeX
```bibtex
@misc{gomez_ponce_2026_cqgs_v2,
  author    = {Gomez Ponce, Daniel-Jose},
  title     = {{Cybernetic Quantum Gauge Spacetime (CQGS): A Systems-Theoretic Approach to Emergent Gravity and Micro--Macro Unification (Version 2.0)}},
  year      = {2026},
  version   = {2.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25403047},
  url       = {https://doi.org/10.5281/zenodo.25403047}
}
```

---

## About the Author

**Daniel-Jose Gomez Ponce** (Dipl.-Päd., Systemic Therapist and Consultant) conducts independent systems-theoretic foundational research focusing on emergence, cybernetics, complex systems, and spacetime modeling.

---

## Kurzbeschreibung (Deutsch)

Dieses Repository (**Version 2.0**) dokumentiert das Forschungsprojekt **Kybernetische Quanten-Eichraumzeit (CQGS)** von **Daniel-Jose Gomez Ponce** (Diplom-Pädagoge, Systemischer Therapeut und Berater). Das Modell verbindet diskrete Quantengravitation (Causal Sets, emergente Raumzeit, Ollivier–Ricci-Krümmung) und diskrete $U(1)$-Gittereichtheorie (Wilson-Loops) mit Prinzipien der Kybernetik und Systemtheorie (Homöostase, Markov-Decken, Prinzip der freien Energie).

### Enthaltene Dateien im Repository
- `01_Cybernetic_Quantum_Gauge_Spacetime_Updated201226.pdf` — Begutachtetes englisches Preprint-Paper (Revidierte Version 2.0 inklusive Abbildungen, Dimensionsanalyse und Literaturverzeichnis)
- `02_cybernetic_quantum_spacetime_v2.py` — Ausführbare Python/PyTorch-Simulationssuite (Module 1, 2a, 2b, 3 und 4)
- `03_Cybernetic_Quantum_Gauge_Spacetime_Code_v2.pdf` & `03_Cybernetic_Quantum_Gauge_Spacetime_Code_v2_DE.pdf` — Formatierte Quellcode-Dokumentation auf Englisch und Deutsch
- `04_Cybernetic_Quantum_Gauge_Spacetime_Overview_v2.pdf` & `04_Cybernetic_Quantum_Gauge_Spacetime_Overview_v2_DE.pdf` — Kompakte technische und architektonische Projektübersicht auf Englisch und Deutsch
- `README.md`, `CITATION.cff`, `requirements.txt`, `LICENSE` — Zweisprachige Projektdokumentation, Zitiermetadaten, Abhängigkeiten und duale Lizenz (MIT / CC-BY-4.0)

### Ausführung der Simulation
```bash
pip install numpy scipy torch astropy
python 02_cybernetic_quantum_spacetime_v2.py
```
