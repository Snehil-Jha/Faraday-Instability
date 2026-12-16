# Study of Faraday Instability

This repository contains the code developed as part of a course project for **Non-linear Dynamics**. The project explores Faraday instability, a phenomenon in which vertically oscillated fluids develop surface-wave patterns due to parametric excitation.

## Project Overview

The computational part of the project focuses on studying the **Mathieu equation**:

$$
\ddot{q} + (a^2 + 2b\cos(t))q = 0
$$

The equation is numerically solved using a **symplectic integration scheme** to investigate the behaviour of the system for different values of the parameters \(a\) and \(b\).

## Code Overview

The repository contains a Jupyter Notebook (`symplectic.ipynb`) implementing the numerical simulations.

The main components of the code are:

- **Symplectic Integrator:** Implements a numerical integration scheme to evolve the Mathieu equation over time while maintaining good long-term numerical stability.
- **Parameter Sweep:** Simulates the system over a range of values of \(a\) and \(b\), examining how the system's behaviour changes with these parameters.
- **Stability Visualisation:** Generates contour plots and heatmaps using the maximum displacement attained during simulations, providing a numerical representation of the stability and instability regions.
- **Time Evolution:** Plots the temporal evolution of the system for selected parameter values to illustrate the transition from bounded oscillations to growing amplitudes.

## Requirements

The notebook uses the following Python libraries:

- NumPy
- Matplotlib
- Numba

## Running the Code

1. Clone this repository:
   ```bash
   git clone <repository-url>
   ```
2. Install the required dependencies:
   ```bash
   pip install numpy matplotlib numba jupyter
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook symplectic.ipynb
   ```
4. Run the notebook cells to perform the simulations and generate the plots.

## Report

A separate project report provides the theoretical background, derivation of the relevant equations, stability analysis, and discussion of the results, including the formation of spatial patterns such as square and hexagonal patterns.
