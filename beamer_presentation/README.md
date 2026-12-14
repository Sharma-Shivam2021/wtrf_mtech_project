# WTRF-NILM Beamer Presentation

This folder contains the Beamer slide deck covering both the **theoretical paper explanation** (Yan et al., IEEE TIM 2025) and our **complete from-scratch raw-waveform implementation** in `WTRF_Research_Implementation.ipynb`.

## Contents
- `presentation.tex` — 14-slide 16:9 Beamer presentation (`Boadilla` theme)
- `figures/` — 6 figures extracted directly from the executed cells of `WTRF_Research_Implementation.ipynb`

## Build
Using **Tectonic**:
```powershell
tectonic presentation.tex
```
Or using **pdflatex**:
```powershell
pdflatex presentation.tex
pdflatex presentation.tex
```
