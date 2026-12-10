# Statistical Mechanics with Python

### Numerical Simulations, Monte Carlo Methods & Statistical Physics

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Work_in_Progress-yellow)

## Overview

This repository contains my personal implementations, numerical experiments, and solutions to exercises in **Statistical Mechanics**, developed using Python and Jupyter Notebooks.

The project is based on the [Introduction to Statistical Mechanics in Python](https://github.com/SZapperi/stat-mech-python-course) course repository.

The main objective is to investigate fundamental concepts of statistical physics through computational methods, compare numerical results with theoretical predictions, and explore stochastic processes and Monte Carlo algorithms.

This repository is a **work in progress** and will be progressively updated with new simulations and numerical analyses.

## Projects and Progress

| Project | Main Topics | Status |
|---|---|---|
| Random Walks | Stochastic processes, recurrence and scaling laws | Completed |
| Self-Avoiding Walks | Pivot algorithm, MCMC and scaling exponents | Completed |
| SIR Model | Epidemic spreading and stochastic dynamics | Planned |
| Ising Model | Spin systems and phase transitions | Planned |
| Hopfield Network | Associative memory and neural networks | Planned |

---

## 1. Random Walks and Self-Avoiding Walks

**Notebook:** [3-Random-Walks.ipynb](notebooks/3-Random-Walks.ipynb)

This project investigates the statistical properties of random walks and self-avoiding walks on regular lattices through numerical simulations.

### 1.1 Random Walks in Different Dimensions

I implemented random walk generators in arbitrary spatial dimensions using both iterative and NumPy-based vectorized approaches.

The main objective is to investigate how the expected number of returns to the origin depends on the length of the walk and its spatial dimensionality.

For a random walk of length $N$, the expected number of returns to the origin follows the asymptotic scaling:

$$
\langle T_N \rangle \sim
\begin{cases}
\sqrt{N} & d = 1 \\
\log N & d = 2 \\
C_d & d \geq 3
\end{cases}
$$

For an infinite random walk, the probability of returning to the origin satisfies:

$$
\rho =
\begin{cases}
1 & d = 1,2 \\
< 1 & d \geq 3
\end{cases}
$$

#### Implemented work

- Generation of random walks in arbitrary dimensions.
- Comparison between iterative and vectorized implementations.
- Visualization of one-dimensional and two-dimensional trajectories.
- Numerical estimation of the average number of returns to the origin.
- Monte Carlo simulations for dimensions $d = 1,2,3,4$.
- Investigation of random walk lengths ranging from $10$ to $10^6$.
- Comparison between numerical results and analytical scaling laws.
- Visualization using logarithmic and semi-logarithmic plots.

These simulations illustrate the transition from recurrent to transient random walks as spatial dimensionality increases.

### 1.2 Self-Avoiding Walks (SAWs)

Self-avoiding walks are random walks constrained not to visit the same lattice site more than once.

They are particularly relevant in statistical mechanics and polymer physics, where they provide a simplified description of excluded-volume interactions.

To generate self-avoiding configurations, I implemented the **pivot algorithm**, a Markov Chain Monte Carlo (MCMC) method based on random lattice-preserving transformations.

#### Implemented work

- Detection and counting of self-intersections using NumPy.
- Implementation of two-dimensional rotation matrices.
- Generation of initial self-avoiding configurations.
- Implementation of the pivot algorithm.
- Acceptance and rejection of proposed configurations.
- Generation of Markov chains of self-avoiding walks.
- Visualization of trajectories of different lengths.
- Computational performance analysis using `timeit` and `perf_counter`.
- Investigation of the dependence of numerical estimates on the number of Monte Carlo iterations.

### 1.3 Mean Squared End-to-End Distance

A central objective of this project is to investigate the scaling behavior of the mean squared end-to-end distance:

$$
\langle R_N^2 \rangle \sim A N^{2\nu}
$$

where:

- $N$ is the length of the walk.
- $A$ is a non-universal prefactor.
- $\nu$ is the universal scaling exponent.

For ordinary random walks:

$$
\nu_{\mathrm{RW}} = \frac{1}{2}
$$

For two-dimensional self-avoiding walks, the theoretically predicted exponent is:

$$
\nu_{\mathrm{SAW}} = \frac{3}{4}
$$

Therefore, the expected scaling behaviors are:

$$
\langle R_N^2 \rangle_{\mathrm{RW}} \sim N
$$

$$
\langle R_N^2 \rangle_{\mathrm{SAW}} \sim N^{3/2}
$$

### 1.4 Monte Carlo Simulations and Scaling Exponent Estimation

I performed Monte Carlo simulations to estimate the mean squared end-to-end distance for self-avoiding walks of different lengths.

The numerical analysis includes:

- Investigation of the stability of the estimated mean as a function of the number of Monte Carlo iterations.
- Selection of 2,000 Monte Carlo iterations per simulation.
- Simulations over 20 logarithmically spaced walk lengths between 50 and 1,000.
- Numerical estimation of the scaling exponent.
- Estimation of the non-universal prefactor.
- Comparison between numerical results and theoretical predictions.

To estimate the exponent, I performed a linear regression in logarithmic coordinates:

$$
\log \langle R_N^2 \rangle = 2\nu \log N + \log A
$$

From the fitted slope $m$ and intercept $b$, the parameters are obtained as:

$$
\nu = \frac{m}{2}
$$

$$
A = e^b
$$

The numerical results are compared with the theoretical prediction:

$$
\nu = \frac{3}{4}
$$

This analysis provides a computational investigation of universal scaling behavior in two-dimensional self-avoiding walks.

---

## 2. SIR Model

> Planned

**Notebook:** [5-SIR-Model.ipynb](notebooks/5-SIR-Model.ipynb)

Numerical investigation of epidemic spreading through the Susceptible–Infected–Recovered model.

Planned topics:

- Epidemic spreading dynamics.
- Evolution of susceptible, infected and recovered populations.
- Stochastic simulations.
- Dependence on model parameters.
- Epidemic thresholds.

---

## 3. Ising Model

> Planned

**Notebook:** [4-Ising-Model.ipynb](notebooks/4-Ising-Model.ipynb)

Computational investigation of interacting spin systems and collective phenomena in statistical mechanics.

Planned topics:

- Spin configurations and interaction energy.
- Monte Carlo simulations.
- Magnetization and temperature dependence.
- Phase transitions.
- Critical phenomena.

---

## 4. Hopfield Network

> Planned

**Notebook:** [6-Hopfield-Network.ipynb](notebooks/6-Hopfield-Network.ipynb)

Investigation of associative memory and the connections between neural networks and statistical mechanics.

Planned topics:

- Energy functions.
- Pattern storage and retrieval.
- Network dynamics.
- Memory capacity.
- Connections with interacting spin systems.

---

## Computational Methods

The repository explores several computational techniques used in statistical physics:

- Monte Carlo simulations
- Markov Chain Monte Carlo (MCMC)
- Stochastic processes
- Vectorized numerical computing
- Numerical regression
- Scaling law analysis
- Scientific data visualization
- Computational performance analysis

## Technologies

| Technology | Purpose |
|---|---|
| Python 3 | Scientific programming |
| NumPy | Numerical computations and vectorization |
| Matplotlib | Scientific visualization |
| SciPy | Scientific computing |
| Jupyter Notebook | Interactive numerical experiments |

## Repository Structure

```text
stat-mech-python-course/
├── code/
├── notebooks/
│   ├── 1-Generating-Random-Numbers.ipynb
│   ├── 2-Waiting-for-the-Bus.ipynb
│   ├── 3-Random-Walks.ipynb
│   ├── 4-Ising-Model.ipynb
│   ├── 5-SIR-Model.ipynb
│   ├── 6-Hopfield-Network.ipynb
│   └── ...
├── environment.yml
└── README.md
```

## Installation and Usage

Clone the repository:

```bash
git clone -b livio https://github.com/Livio2004/stat-mech-python-course.git
cd stat-mech-python-course
```

Create and activate the Conda environment:

```bash
conda env create -f environment.yml
conda activate stat-mech-python-course
```

Install JupyterLab:

```bash
conda install jupyterlab
```

Launch JupyterLab:

```bash
jupyter lab
```

Open the desired notebook in the `notebooks/` directory.

## Original Repository and Acknowledgements

This repository is a personal fork of:

- [SZapperi/stat-mech-python-course](https://github.com/SZapperi/stat-mech-python-course)
- Original project: [fontclos/stat-mech-python-course](https://github.com/fontclos/stat-mech-python-course)

The original course materials provide the theoretical background, exercises, and computational framework.

My personal contributions consist of exercise solutions, Python implementations, numerical simulations, scientific visualizations, and statistical analyses developed from the original educational material.

All credit for the original course materials belongs to their respective authors.

## Author

**Livio — Physics Student**

[GitHub Profile](https://github.com/Livio2004)

---

*An ongoing exploration of statistical mechanics through computational physics.*
