# Precalculus: Mathematics for Calculus — Interactive Study Guide & Python Visualizations

![Precalculus Banner](assets/hero_banner.jpg)

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-green)](https://matplotlib.org/)
[![Pandas](https://img.shields.io/badge/Data%20Analysis-Pandas-lightblue)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

An interactive, self-paced computational study companion for **Precalculus: Mathematics for Calculus (5th Edition)** by *James Stewart, Lothar Redlin, and Saleem Watson*. 

This repository bridges the gap between pure algebra/trigonometry and computational visualization. Using Jupyter Notebooks (`.ipynb`), LaTeX equations, and Python libraries (`numpy`, `pandas`, `matplotlib`, `seaborn`), it provides a hands-on sandbox for exploring fundamental precalculus concepts, plotting mathematical curves, performing matrix computations, and modeling real-world behavior.

---

## 🗺️ Repository Map & Directory Structure

Here is a structured overview of all chapters and corresponding notebooks available in this project:

| Chapter | Topic / Section | Notebook Files | Description |
| :--- | :--- | :--- | :--- |
| **Chapter 1: Fundamentals** | 1.1 Real Numbers | `real-numbers (3).ipynb`, `Real_numbers.ipynb` | Covers properties of real numbers, set notation, and rational vs. irrational numbers. |
| | 1.2 Exponents & Radicals | `exponents-and-redicals.ipynb` | Rules of exponents, scientific notation, and simplifying radical expressions. |
| | 1.3 Algebraic Expressions | `algebraic-expressions.ipynb` | Polynomial operations, expansion formulas, and factoring. |
| | 1.4 Rational Expressions | `rational-expressions.ipynb` | Simplifying rational domains, finding LCD, and compound fractions. |
| | 1.5 Equations | `equations (1).ipynb` | Linear, quadratic, fractional, and radical equations. |
| | 1.6 Modeling with Equations | `modeling-with-equations.ipynb` | Translating word problems into algebraic models. |
| | 1.7 Inequalities | `inequalitnies.ipynb` | Solving linear, nonlinear, and absolute value inequalities. |
| | 1.8 Coordinate Geometry | `coordinate-geometry.ipynb` | Distance formula, midpoint formula, and circle equations. |
| | 1.9 Lines | `lines-in-coordinate-geometry.ipynb` | Slope, equations of lines, parallel & perpendicular conditions. |
| **Chapter 2: Functions** | 2.1 Functions | `functions.ipynb` | Defining functions, mapping inputs/outputs, domain & range. |
| | 2.2 Graphs of Functions | `graphs_of_functions.ipynb` | Vertical line test, plotting basic parent functions. |
| | 2.3 Increasing & Decreasing | `Increase_decrease_functions.ipynb` | Checking intervals of increase/decrease and local extrema. |
| | 2.4 Transformations | `tranformations_of_functions.ipynb` | Vertical/horizontal shifts, reflections, and scaling. |
| | 2.5 Quadratic Functions | `Quadratic_func_maxima_minima.ipynb` | Finding vertex, axis of symmetry, and solving max/min word problems. |
| | 2.6 Combining Functions | `Combining_functions.ipynb` | Sums, differences, products, quotients, and compositions of functions. |
| | 2.6 Discovery Project | `Discovery_Project.ipynb` | Computational project on composition of functions. |
| | 2.7 Inverse Functions | `1_to_1_and_inverse_funcs.ipynb` | One-to-one functions, horizontal line test, and finding inverses. |
| | 2.8 Discovery Project | `Discovery_project_2.ipynb` | Modeling Olympic Pole Vault heights over time using CSV data. |
| **Chapter 3: Polynomials** | 3.1 Polynomial Graphs | `polynomial_funs_and_graphs.ipynb` | End behavior, local extrema, and graphing polynomial functions. |
| | 3.2 Real Zeros | `real_zeros_of_polynomial.ipynb` | Rational Zeros Theorem, synthetic division, Descartes' Rule of Signs. |
| | 3.3 Rational Functions | `rational_functions.ipynb` | Vertices, horizontal asymptotes, vertical asymptotes, slant asymptotes. |
| | 3.3 Discovery Project | `discovery_project.ipynb` | Advanced exploration of polynomial curves. |
| **Chapter 4: Exp & Log** | 4.1 Exponential | `exponential_functions.ipynb`, `Compound_interest.ipynb` | Modeling exponential growth, Euler's number ($e$), and compounding interest. |
| | 4.2 Logarithmic | `logarithmic_functions.ipynb` | Defining logs, natural logs ($ln$), and plotting log scales. |
| | 4.3 Laws of Logarithms | `Laws_of_logs.ipynb` | Product, quotient, and power laws of logs, change of base formula. |
| | 4.4 Exp & Log Equations | `exp_and_log_equations.ipynb` | Solving algebraic equations involving $e^x$ and $\log(x)$. |
| | 4.5 Modeling | `Modeling_with_exps_and_logs.ipynb` | Radioactive decay, Newton's Law of Cooling, and population growth. |
| **Chapter 5: Trigonometry** | 5.1 Real Numbers Trig | `Trignometric_functions_of_real_numbers.ipynb` | Unit circle, periodic sine/cosine waves, and trigonometric functions. |
| **Chapter 8: Polar & Vectors** | 8.3 Vectors & Dot Product | `vectors_and_dot_product.ipynb` | Vector components, addition, scalar multiplication, and dot products. |
| **Chapter 9: System of Eqs** | 9.1 Systems of Equations | `system_of_equations.ipynb` | Solving linear systems using substitution and elimination. |
| | 9.2 Systems in Variables | `system_of_eqs_in_variables.ipynb` | Multivariable systems and solving using Gaussian Elimination. |
| | 9.3 Matrices | `metrices.ipynb` | Augmented matrices, elementary row operations, and matrix math. |
| | 9.4 Systems of Inequalities | `System_of_inequalities.ipynb` | Graphing regions bounded by linear and non-linear inequalities. |
| | 9.5 Discovery Project | `Discorvery_project.ipynb` | Custom systems of equations and modeling project. |

---

## 🚀 Key Features

* **LaTeX Integrated Mathematics:** Notebooks are packed with clear, mathematical formulations in LaTeX format (e.g., $A(B+C) = AB + AC$, $y = a(x-h)^2 + k$, and $\begin{bmatrix} a & b \\ c & d \end{bmatrix}$) mapping formulas directly to their programmatic representation.
* **Matplotlib & Seaborn Plots:** Visualize abstract math. Graph trigonometric waves, vector spaces, shaded inequality boundaries, asymptotes, and coordinate grids interactively.
* **Real Data Modeling:** Features projects like `Discovery_project_2.ipynb` which uses a real dataset (`olympic_pole_vault_medalists.csv`) to plot medal-winning heights and fit mathematical curves to predict future results.
* **HTML Notebook Previews:** Ready-to-view `.html` files are supplied for select notebooks (e.g., matrices, rational functions, discovery projects) so you can review content instantly without opening Jupyter.

---

## 🛠️ Getting Started & Installation

To run these notebooks locally and interact with the visualizations, follow these simple setup steps:

### Prerequisites
Make sure you have **Python 3.8+** installed on your system. 

### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/Precalculus.git
cd Precalculus
```

### 2. Install Dependencies
Install all the required python plotting and data science libraries using the provided `requirements.txt` file:
```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter
Start the notebook environment in your browser:
```bash
jupyter notebook
```
Navigate to any of the chapter directories to load, run, and modify the notebooks!

---

## 📊 Sample Visualizations

Here are examples of mathematical graphs rendered in the notebooks:

### Trigonometric Functions & Unit Circle Waves
*Plotting $f(x) = \sin(x)$ and $g(x) = \cos(x)$ over real number domains:*
![Trigonometric Plot](Chapter%205%20trignomtric%20functions%20of%20real%20numbers/image.png)

### Systems of Inequalities & Bounded Regions
*Plotting intersecting curves and shading solution spaces:*
![Inequalities Plot](Chapter%203%20%20polynomial%20and%20rational%20funtions/Discovery%20project/Screenshot%20(15).png)

---

## 🧮 Technology Stack

* **Language:** Python 3.x
* **Core Libraries:**
  * [NumPy](https://numpy.org/) — Multi-dimensional arrays and vector algebra.
  * [Pandas](https://pandas.pydata.org/) — Data frames and CSV parsing.
  * [Matplotlib](https://matplotlib.org/) — Core plotting and mathematical graphs.
  * [Seaborn](https://seaborn.pydata.org/) — Premium styling and statistical data plotting.
  * [Jupyter Client](https://jupyter.org/) — Rich interactive runtime workspace.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! If you have suggestions to improve the explanations, add new interactive models, or fix typos:
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
