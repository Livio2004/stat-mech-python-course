# Statistical Mechanics with Python

### Numerical Simulations, Monte Carlo Methods & Statistical Physics

This repository contains my personal implementations, numerical experiments, and solutions to exercises in **Statistical Mechanics**, developed using Python and Jupyter Notebooks.

The project is based on the original [Introduction to Statistical Mechanics in Python](https://github.com/SZapperi/stat-mech-python-course) repository by Stefano Zapperi.

My goal is to explore fundamental concepts of statistical physics through numerical simulations, compare computational results with theoretical predictions, and develop a deeper understanding of stochastic processes and Monte Carlo methods.

The repository is a **work in progress** and will be updated as I complete additional exercises and simulations.

## Projects and Progress

| Topic | Description | Status |
|---|---|---|
| Random Walks | Random walks in multiple dimensions, return probabilities and scaling laws | Completed |
| Self-Avoiding Walks | Pivot algorithm, Monte Carlo simulations and critical exponent estimation | Completed |
| SIR Model | Stochastic epidemic spreading and population dynamics | Planned |
| Ising Model | Spin systems, Monte Carlo simulations and phase transitions | Planned |
| Hopfield Network | Associative memory and statistical mechanics of neural networks | Planned |

## 1. Random Walks and Self-Avoiding Walks

**Notebook:** [3-Random-Walks.ipynb](notebooks/3-Random-Walks.ipynb)

This project investigates the statistical properties of random walks and self-avoiding walks through computational simulations.

### Random Walks in Different Dimensions

I implemented random walk generators in arbitrary dimensions using both iterative and NumPy-based vectorized approaches.

The simulations investigate the dependence of random walk behavior on spatial dimensionality, focusing on the average number of returns to the origin.

For a random walk of length \(N\), the expected number of returns to the origin follows the asymptotic scaling:

\[
\langle T_N \rangle \sim
\begin{cases}
N^{1/2} & d=1 \\
\log N & d=2 \\
\text{constant} & d\geq 3
\end{cases}
\]

**Implemented work:**

- Generation and visualization of random walks in one and two dimensions.
- Vectorized generation of random walks using NumPy.
- Numerical estimation of the average number of returns to the origin.
- Comparison between numerical results and theoretical scaling laws.
- Investigation of return statistics in dimensions \(d=1,2,3,4\).
- Visualization using logarithmic and semi-logarithmic plots.

These simulations illustrate how dimensionality affects recurrence and transience in stochastic processes.

### Self-Avoiding Walks and the Pivot Algorithm

The second part of the notebook focuses on **Self-Avoiding Walks (SAWs)**, which are random walks constrained not to visit the same lattice site more than once.

Self-avoiding walks are particularly relevant to polymer physics, where they provide a simplified description of excluded-volume interactions.

I implemented the **pivot algorithm**, a Monte Carlo method used to generate self-avoiding configurations through random lattice-preserving rotations.

**Implemented work:**

- Detection and counting of self-intersections in random walks.
- Implementation of two-dimensional pivot transformations.
- Generation of initial self-avoiding configurations.
- Monte Carlo updates with rejection of intersecting configurations.
- Visualization of self-avoiding walks of different lengths.
- Investigation of computational performance and simulation times.
- Study of the dependence of numerical estimates on the number of Monte Carlo iterations.

### Mean Squared Displacement and Critical Exponents

A central objective of the project is to investigate the scaling behavior of the mean squared end-to-end distance:

\[
\langle R_N^2 \rangle \sim A N^{2\nu}
\]

For ordinary random walks, \(\nu=1/2\), while for two-dimensional self-avoiding walks the expected exponent is:

\[
\boxed{\nu = \frac{3}{4}}
\]

I performed Monte Carlo simulations for different walk lengths and estimated the scaling exponent using a log-log linear regression:

\[
\log \langle R_N^2 \rangle
=
\log A + 2\nu\log N
\]

The numerical analysis includes:

- Sampling self-avoiding configurations using the pivot algorithm.
- Estimating the mean squared end-to-end distance.
- Studying the dependence on Monte Carlo sampling length.
- Performing log-log linear fits to estimate the exponent \(\nu\).
- Comparing the numerical scaling behavior with the theoretical prediction.

The notebook provides a computational investigation of **universal scaling behavior in two-dimensional self-avoiding walks**.

## 2. Upcoming Projects

The following topics are part of the original course materials and are planned for future personal implementations.

### SIR Model

Study of epidemic spreading through the Susceptible–Infected–Recovered model, with a focus on stochastic dynamics, infection processes and the evolution of population compartments.

### Ising Model

Numerical investigation of interacting spin systems, magnetization, phase transitions and Monte Carlo sampling methods.

### Hopfield Network

Exploration of associative memory in neural networks, with particular attention to energy functions, stored patterns and connections with statistical mechanics.

## Technologies

- **Python 3**
- **NumPy** — numerical computations and array operations
- **Matplotlib** — scientific visualization
- **SciPy** — scientific computing
- **Jupyter Notebook** — interactive numerical experiments

## Getting Started

Clone this repository:

```bash
git clone -b livio https://github.com/Livio2004/stat-mech-python-course.git
cd stat-mech-python-course
```

Create the Conda environment using the provided configuration:

```bash
conda env create -f environment.yml
conda activate stat-mech-python-course
```

Launch Jupyter Notebook or JupyterLab and open the notebooks in the `notebooks/` directory.

## Original Repository and Acknowledgements

This repository is a personal fork of [SZapperi/stat-mech-python-course](https://github.com/SZapperi/stat-mech-python-course), itself based on the original project by [fontclos](https://github.com/fontclos/stat-mech-python-course).

The original notebooks provide the theoretical background, exercises and computational framework.

**My contributions** consist of personal exercise solutions, Python implementations, numerical experiments, simulations, visualizations and analyses added to the original material.

Credit for the original educational content belongs to its respective authors.

## Author

**Livio** — Physics Student

[GitHub Profile](https://github.com/Livio2004)

---

*This repository documents my ongoing exploration of statistical mechanics through computational physics.*
