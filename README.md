# Feyza Mert

M2 Bioinformatics student at Nantes Université, specializing in structural bioinformatics.

My work starts from a simple observation: the tools we use to model proteins are built on assumptions that do not always hold. Metal binding sites are a good example. Classical docking and standard force fields struggle to represent the coordination of a zinc ion, yet these sites are at the heart of many therapeutic targets. I am interested in understanding where these methods fail, why, and how to build more faithful models of molecular recognition. In the long run, I aim to pursue a PhD in in silico drug design.

---

## Research experience

**Structural Bioinformatics Intern** · BFA Laboratory (CNRS UMR 8251 / Inserm ERL 1133), Université Paris Cité
*IsPP team, supervised by Pr. Anne-Claude Camproux · Mar–May 2026*

- 500 ns molecular dynamics of the MT3-MMP catalytic domain (PDB 1RM8), holo and apo, with GROMACS; active-site stability and flexibility (RMSD/RMSF)
- Multi-conformation redocking of Batimastat with AutoDock Vina: none of the 20 poses fell under 2 Å from the crystallographic reference
- Identified the limits of AMBER99SB-ILDN for Zn²⁺ coordination and explored a dedicated parameterization with MCPB.py

This internship showed me that a well-run docking can still be wrong, and that checking predictions against experimental structures is part of the method rather than an afterthought.

**In Silico Drug Design Intern** · ECE Research Group, Biruni University, Istanbul
*Supervised by Pr. Abdulilah Ece · Apr–May 2025*

- Prepared acetylcholinesterase (PDB 4EY7) for molecular docking (AutoDock, Flare)
- Designed and evaluated about fifteen candidate ligands by virtual screening
- Analyzed ligand–receptor interactions and complex stability by molecular dynamics

---

## Projects

### [PAM50 Topological Datascape](https://github.com/feyza-mert/pam50-topological-datascape)

*Computational oncology · Transcriptomics · Topological data analysis*

**Question:** Breast cancer subtypes are usually treated as discrete categories. Are they really separate, or do tumors move along a continuum?

**Approach:** We projected 1,231 TCGA-BRCA samples into the 50-gene PAM50 space, delineated each subtype with convex hulls and k-NN geodesic distances, mapped their intersections with an UpSet framework, then aligned Gene Ontology pathway activity with each category.

**Result:** The hybrid Luminal A ∩ Luminal B region holds more samples than the pure Luminal B core, which supports a continuous proliferative gradient between luminal subtypes. The same geometry was used to infer labels for 710 unlabeled samples, validated by canonical markers (ESR1, PGR, MKI67, KRT5).

<p align="center">
  <img src="https://raw.githubusercontent.com/feyza-mert/pam50-topological-datascape/main/results/figures/fig3_upset_topology_521.png" alt="UpSet topology of PAM50 subtypes" width="80%">
</p>

`R` · `Python` · `PCA` · `Convex hulls` · `UpSet` · `GO:BP` · *Team project, M2 Bioinformatics*

---

## Skills

**Molecular modeling:** GROMACS (AMBER99SB-ILDN, CHARMM36), AutoDock Vina, AutoDock/Flare, PyMOL, VMD, AmberTools/ACPYPE, MCPB.py

**Programming:** Python, R (PCA, HCA, statistical testing), Bash, C++

**Environment:** Linux, Git, LaTeX

**Languages:** French (bilingual), Turkish (bilingual), English (intermediate)

---

## Education

**MSc Bioinformatics** · Nantes Université · 2025–2027
M2 with a Structural Bioinformatics option · M1 Bioinformatics & Biostatistics, thesis graded 17.5/20

**BSc Life Sciences, Molecular & Cellular Biology** · Le Mans Université · 2022–2025

---

## Outside the lab

I have practiced karate since childhood (black belt, 1st Dan) and competed until 2018, winning at departmental, regional and national level. I enjoy experimental and molecular gastronomy, which is chemistry by other means, and I read widely. I also tutored 43 second-year students in genetics at Le Mans Université.

---

[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · [Email](mailto:feyza.mert@laposte.net)
