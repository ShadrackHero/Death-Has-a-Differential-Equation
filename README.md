# Death Has a Differential Equation

### A Computational Investigation into the Mathematics of Post-Mortem Cooling

**Author:** Shadreck Ngomane  
**Research Series:** The Mathematics of Everything  
**Edition:** 001  
**Research Type:** Computational and Simulation-Based Research

---

## Abstract

This investigation explores the mathematical, physical and statistical
principles underlying post-mortem cooling.

Using differential equations, numerical simulations, inverse modelling,
statistical inference and machine learning, the study examines how
thermal systems evolve over time and the mathematical limitations
associated with reconstructing their histories.

The investigation combines theoretical derivations with reproducible
computational experiments and interactive scientific visualizations.

## Research Objectives

- Derive and investigate Newton's law of cooling.
- Compare analytical and numerical differential equation solutions.
- Investigate thermal half-life and exponential decay.
- Examine inverse problems and parameter non-identifiability.
- Quantify sensitivity to measurement uncertainty.
- Simulate one-dimensional and two-dimensional heat diffusion.
- Investigate uncertainty through Monte Carlo simulations.
- Explore Bayesian inference and prior sensitivity.
- Compare mathematical and machine learning estimators.
- Investigate physics-guided residual learning.

## Mathematical and Computational Framework

| Discipline | Methodology |
|---|---|
| Applied Mathematics | Ordinary and partial differential equations |
| Thermodynamics | Newton's law of cooling and Fourier's law |
| Numerical Analysis | Runge-Kutta and finite difference methods |
| Mathematical Analysis | Fourier series and exponential decay |
| Inverse Problems | Identifiability and ill-conditioning |
| Mathematical Statistics | Sensitivity and uncertainty analysis |
| Probability Theory | Monte Carlo simulations |
| Bayesian Statistics | Posterior distributions and credible intervals |
| Machine Learning | Linear Regression and Random Forest |
| Hybrid Modelling | Physics-guided residual learning |
| Scientific Visualization | Static, interactive and animated figures |

## Selected Scientific Visualizations

### Newton's Law of Cooling

![Cooling curves](figures/static/01_thermodynamic_clock.png)

### Parameter Non-Identifiability

![Cooling histories](figures/static/02_many_histories.png)

### Spatial Heat Diffusion

![Heat diffusion](figures/static/03_heat_has_a_geography.png)

### Sensitivity of the Inverse Model

![Sensitivity analysis](figures/static/04_temperature_memory.png)

### Statistical Uncertainty

![Monte Carlo uncertainty](figures/static/05_disappearing_certainty.png)

### Machine Learning Performance

![Machine learning](figures/static/06_machine_learning_limitations.png)

### Animated Thermal Simulation

![Thermal diffusion](figures/animations/thermal_diffusion.gif)

## Principal Findings

The computational experiments demonstrate that:

- Thermal systems exhibit nonlinear cooling behaviour.
- Different thermal histories can produce identical observations.
- Inverse reconstruction becomes increasingly ill-conditioned
  near thermal equilibrium.
- Geometry and boundary conditions influence thermal evolution.
- Measurement uncertainty propagates nonlinearly.
- Bayesian inference becomes sensitive to prior assumptions
  when observations contain limited information.
- Machine learning can improve certain predictions within
  controlled experimental conditions but cannot automatically
  recover missing physical information.

These findings are conditional on the mathematical assumptions
and synthetic experimental design used throughout the investigation.

## Technology Stack

- Python
- NumPy
- Pandas
- SciPy
- SymPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
Death-Has-a-Differential-Equation/
|
|-- data/
|   |-- processed/
|   |-- synthetic/
|
|-- notebooks/
|   |-- 01_thermodynamic_investigation.ipynb
|
|-- figures/
|   |-- static/
|   |-- interactive/
|   |-- animations/
|
|-- reports/
|-- references/
|-- scripts/
|
|-- requirements.txt
|-- README.md
|-- .gitignore
```

## Reproducibility

Clone the repository:

```bash
git clone https://github.com/ShadrackHero/Death-Has-a-Differential-Equation.git

cd Death-Has-a-Differential-Equation
```

Create a Python virtual environment:

```cmd
python -m venv .venv
```

Install the required dependencies on Windows:

```cmd
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Launch Jupyter Notebook:

```cmd
.venv\Scripts\python.exe -m notebook
```

Open the investigation notebook and execute all cells
in sequential order.

## Data and Scientific Disclosure

All experimental datasets used in this investigation are
synthetic and were generated through mathematical models,
numerical simulations and assumed probability distributions.

No human subjects, deceased human bodies, medical records
or empirical forensic measurements were used.

The study is an educational and computational investigation,
not a validated forensic method for determining time of death.

## Research Limitations

- Idealized mathematical assumptions.
- Hypothetical thermal properties.
- Simplified boundary conditions.
- Assumed measurement error distributions.
- Dependence on synthetic training data.
- Absence of empirical forensic validation.

## Development Disclosure

AI-assisted tools supported code development, mathematical
explanations and documentation. The computational experiments
were executed and reviewed by the author.

## Companion Publications

- Medium: Death Has a Differential Equation — forthcoming.
- Kaggle: Thermodynamic Modelling of Post-Mortem Cooling — forthcoming.

## Author

**Shadreck Ngomane**

Applied Mathematics | Mathematical Statistics |
Data Science | Scientific Computing | Machine Learning

[GitHub](https://github.com/ShadrackHero)

---

*The Mathematics of Everything — Edition 001*