
  <img src="assets/MS2Lens_Logo.svg" alt="MS2Lens Logo" width="380" />
</p>

<h3 align="center">Diagnostic MS/MS Fragment &amp; Neutral Loss Analyzer</h3>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-0e9f9b.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Version-1.0-0f2942.svg" alt="Version 1.0" />
</p>

---

## Overview

**MS2Lens** is a lightweight, zero-dependency, client-side web application for inspecting, filtering, and comparing tandem mass spectrometry (MS/MS) datasets in untargeted metabolomics and chemical ecology.

MS2Lens lets users upload arbitrary `.mgf`, `.csv`, `.tsv`, or `.txt` files, map which columns or metadata headers contain precursor ions, MS/MS fragment *m/z* values, optional fragment intensities, and custom annotations to discover shared diagnostic fragments, shared neutral losses, and unique product ions.

All processing runs **100% locally in your browser** — no installation, no backend server, and no data ever leaves your computer.

---

## Quick Start

1. Download [`MS2LensV1.html`](MS2LensV1.html).
2. Double-click `MS2LensV1.html` to open it in any modern desktop web browser (Chrome, Edge, Firefox, Safari).

---

## Key Features

| Module | Capabilities |
| :--- | :--- |
| **Format-Agnostic Import Mapper** | Supports unlimited `.mgf`, `.csv`, `.tsv`, and `.txt` files via drag-and-drop or multi-file selection. Auto-detects delimiters (`,`, `;`, `\t`, `\|`, whitespace), European decimal commas, and UTF-8 BOMs. Supports both **wide** (one row per spectrum: paired, *m/z*-only, or separate *m/z* + intensity columns) and **long** (one row per peak) tables, plus custom MGF header keys. Fragment intensities are strictly optional. Re-map any file anytime (`Map`) or copy a file's mapping to all other files of the same format (`→All`). |
| **Multi-Column Filtering** | Filter dropdown automatically adapts to every column or header key imported across your files: Precursor *m/z* (prefix or tolerance), MS/MS Fragment *m/z*, MS/MS Neutral Loss / Mass Difference, Fragment Intensity (`>=`, `<=`, ranges), and any imported metadata columns (substring, comparators, or numeric ranges). Supports both **`ppm`** and **`Da`** mass tolerances. |
| **Interactive MS/MS Stick Plots** | Every tile in **Results** and **Workspace** pairs an interactive vector MS/MS stick plot with its scrollable peak list: hover any peak for exact *m/z*, raw & relative intensity, and `Δ` from precursor; click any two peaks to measure `Δm/z` interactively; drag horizontally to zoom; double-click or click `Reset View` to restore. Gracefully renders position-only spectra when intensities are omitted. |
| **Workspace Comparisons** | Stage selected features in **Workspace** and compute **Common Fragments**, **Common Neutral Losses** (with fast branch-and-bound elemental formula estimation in `mDa` & `ppm`), and **Distinct Fragments** with configurable minimum-spectrum overlap and one-click CSV export. |
| **Visual Neutral-Loss Arrows** | Selecting any row in **Common Neutral Losses** renders the MS/MS stick plots of all Workspace features with horizontal double-headed arrows and dashed leaders highlighting the exact two fragment peaks involved in each neutral loss. |
| **Mirror Plot Generation (`.svg`)** | Check any **2 features** in **Workspace** and click **`Export Mirror Plot (.SVG)`** to download a clean vector graphic. |

---

## Example Files & Short Walkthrough

Two example files are provided under [`examples/`](examples/):

1. **[`examples/<PUBLICATION_DATASET>.mgf`](examples/)** — MS/MS dataset from the accompanying publication *(place your publication `.mgf` file in `examples/` and replace `<PUBLICATION_DATASET>.mgf` with its filename)*.
2. **[`examples/MS2Lens_Blueprint.csv`](examples/MS2Lens_Blueprint.csv)** — Ready-to-edit CSV template for entering your own MS/MS spectra manually, containing four columns:

| Column | Required? | Example Entry |
| :--- | :---: | :--- |
| `Precursor ion` | Optional | `225.0659` |
| `MS/MS fragments` | **Required** | `179.0604 207.0553 225.0659` |
| `Fragment Intensities` | Optional (leave blank if unknown) | `14200 68500 100000` |
| `Other` | Optional (filterable metadata) | `PCA (example with intensities)` |

### Short Walkthrough
1. Open `MS2LensV1.html` and drag-and-drop `examples/<PUBLICATION_DATASET>.mgf` (or `examples/MS2Lens_Blueprint.csv`) into **Data Sources**, then click **Import Mapped Data**.
2. Select **Show All Loaded Spectra**, check features of interest, and click **Add Selected to Workspace**.
3. In **Workspace**, set tolerance to **`0.005 Da`** (or **`10 ppm`**) and click **Compare Neutral Losses** to see shared neutral losses with horizontal arrows directly on each MS/MS spectrum.
4. Return to **Workspace**, check 2 features, and click **Export Mirror Plot (.SVG)** to save a vector mirror plot.

---

## License

This project is released under the [MIT License](LICENSE).
