<h1 align="center">rf-energy-harvesting</h1>

<p align="center">
  <em>Ambient RF rectenna architecture · CST antenna simulation · Greinacher Schottky rectification · LTC3108-1 PMU</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="LaTeX" />
  <img src="https://img.shields.io/badge/CST_Studio-1A1B27?style=for-the-badge" alt="CST Studio Suite" />
  <img src="https://img.shields.io/badge/Author-Muja_Kayadan-FE428E?style=for-the-badge" alt="Author: Muja Kayadan" />
  <a href="https://github.com/mujakayadan/rf-energy-harvesting/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/mujakayadan/rf-energy-harvesting/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI" alt="CI" />
  </a>
</p>

---

Ambient radio-frequency (RF) signals are everywhere, yet harvesting usable DC power from microwatt-level waves requires careful co-design across the antenna, matching network, rectifier, and boost converter. **rf-energy-harvesting** documents the electromagnetic antenna simulations, Greinacher Schottky rectifier design, and `LTC3108-1` power management architecture for a battery-free wireless sensor front-end.

## System Pipeline

```mermaid
flowchart LR
  Ant["Receiving Antenna (Patch / Monopole)"] --> IMN["Impedance Matching & BPF"]
  IMN --> Rect["Greinacher Schottky Rectifier"]
  Rect --> PMU["LTC3108-1 Step-Up PMU"]
  PMU --> Load["Low-Power Sensor Load"]
```

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>CST Antenna Simulations</h3>
      <p>3D far-field radiation patterns for a circularly polarized microstrip patch (3.94 dB peak gain) and a quarter-wave monopole (8.21 dB peak E-theta gain).</p>
      <p><a href="paper/sections/03_antenna_design.tex"><code>paper/sections/03_antenna_design.tex</code></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Matching &amp; Greinacher Rectifier</h3>
      <p>Complex conjugate matching with an m-derived bandpass filter and series-RLC network feeding a modified single-stage full-wave Greinacher Schottky doubler.</p>
      <p><a href="paper/sections/04_matching_and_rectifier.tex"><code>paper/sections/04_matching_and_rectifier.tex</code></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Ultra-Low-Voltage PMU</h3>
      <p>LTC3108-1 boost converter starting from 20 mV inputs to regulate a 2.2 V LDO output and reservoir storage capacitor for intermittent loads.</p>
      <p><a href="paper/sections/05_power_management_and_losses.tex"><code>paper/sections/05_power_management_and_losses.tex</code></a></p>
    </td>
    <td width="50%" valign="top">
      <h3>Compiled Manuscript &amp; Diagrams</h3>
      <p>Single-column LaTeX manuscript with TikZ system and circuit schematics, BibTeX references, and compiled PDF output.</p>
      <p><a href="paper/main.pdf"><code>paper/main.pdf</code></a></p>
    </td>
  </tr>
</table>

## Building the Paper

Requires a standard TeX distribution (`pdflatex` and `bibtex`):

```bash
cd paper
pdflatex -interaction=nonstopmode main.tex
bibtex main
pdflatex -interaction=nonstopmode main.tex
pdflatex -interaction=nonstopmode main.tex
```

To rebuild the TikZ standalone figures:

```bash
cd paper/figures
pdflatex -interaction=nonstopmode system_architecture.tex
pdflatex -interaction=nonstopmode greinacher_rectifier.tex
```

## Repository Layout

```text
rf-energy-harvesting/
├── .github/workflows/
│   ├── ci.yml                     # LaTeX PDF build verification
│   └── notify-blog.yml            # Triggers blog-mujakayadan paper sync on paper/** push
├── paper/
│   ├── figures/                   # TikZ standalone diagrams (.tex/.pdf/.png) and CST plots
│   ├── sections/                  # Modular LaTeX sections (01 through 06)
│   ├── main.pdf                   # Compiled manuscript
│   ├── main.tex                   # Root LaTeX document
│   └── refs.bib                   # Peer-reviewed BibTeX bibliography
└── README.md
```
