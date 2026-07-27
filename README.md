# MATPLOTLIB-data-science
# Matplotlib Learning Notes

Personal study notebooks covering Matplotlib fundamentals and advanced visualization techniques, built as part of a self-directed data analytics / data science learning path.

## 📁 Contents

| Notebook | Focus |
|---|---|
| `session_23_matplotlib.ipynb` | Matplotlib fundamentals |
| `session_24_advanced_matplotlib.ipynb` | Advanced Matplotlib & Pandas plotting |

---

## 📘 Session 23 — Matplotlib Fundamentals

Covers the core plot types and styling options, using both synthetic data and real datasets (cricket stats, tips, IPL data).

**Topics covered:**
- Types of data: numerical vs categorical
- **Line plots** — single/multiple lines, from lists and pandas DataFrames
- Styling: labels, titles, colors (hex codes), line width/style, markers
- Legends and legend positioning
- Axis limits (`xlim`, `ylim`) and grids
- **Scatter plots** — `plt.scatter()` vs `plt.plot('o')`, color mapping, marker size
- **Bar charts** — vertical/horizontal, grouped bar charts, stacked bar charts, tick positioning
- **Histograms** — custom bins, log scale
- **Pie charts** — labels, `autopct`, custom colors, explode & shadow effects
- Changing plot styles (`plt.style.use()`)
- Saving figures (`plt.savefig()`)

---

## 📗 Session 24 — Advanced Matplotlib

Builds on Session 23 with multi-dimensional plots, the object-oriented (`fig, ax`) API, and Pandas' built-in plotting.

**Topics covered:**
- Colored scatter plots with `cmap` and `alpha` (Iris dataset)
- Controlling figure size (`plt.figure(figsize=...)`)
- Annotations with `plt.text()`
- Horizontal/vertical reference lines (`axhline`, `axvline`)
- **Subplots**
  - `plt.subplot()` (state-based)
  - `plt.subplots(nrows, ncols)` (object-oriented API)
  - Shared axes (`sharex`)
  - `fig.add_subplot()`
- **3D plotting**
  - 3D scatter plots (`scatter3D`)
  - 3D line plots
  - 3D surface plots (`plot_surface`) with colorbars
- **Contour plots** (`contour`, `contourf`)
- **Heatmaps** using `plt.imshow()` (IPL ball-by-ball data)
- **Pandas `.plot()` API**
  - Scatter, line, bar (single/grouped/stacked), histogram, pie
  - Subplots directly from DataFrames
  - Plotting from multi-index / pivot tables

---

## 🛠️ Requirements

```bash
pip install numpy pandas matplotlib seaborn
```

## 📊 Datasets Used

These notebooks reference external CSV/NPY files (not included here), such as:
`sharma-kohli.csv`, `batter.csv`, `batsman_season_record.csv`, `vk.csv`, `big-array.npy`, `gayle-175.csv`, `iris.csv`, `IPL_Ball_by_Ball_2008_2022.csv`.

Place these files in the same working directory (or update file paths) before re-running the notebooks.

## ▶️ How to Run

```bash
jupyter notebook session_23_matplotlib.ipynb
jupyter notebook session_24_advanced_matplotlib.ipynb
```

## 📝 Notes

Part of a broader Data Analyst / Data Engineer / AI-ML self-study roadmap, covering visualization as a foundational EDA (Exploratory Data Analysis) skill.
