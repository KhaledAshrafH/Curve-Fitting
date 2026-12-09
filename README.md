<div align="center">

<img src="Curve-Fitting-cover-rounded.png" alt="Curve Fitting cover" width="100%" />

# Curve Fitting

**Evolves polynomial coefficients for a set of data points with a real-coded genetic algorithm in C++20: tournament selection, single-point crossover, non-uniform mutation and elitist replacement.**

<p>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white" alt="CMake" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/curve-fitting"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Curve-Fitting/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Curve Fitting** finds the coefficients of a polynomial of degree *d* that fits a set of data points, using a **real-coded genetic algorithm** written in C++20. Instead of solving the least-squares normal equations, it evolves a population of candidate coefficient vectors, scored by their **mean squared error**, through tournament selection, crossover, **non-uniform mutation** and elitist replacement. The program reads any number of datasets from one input file and writes a coefficient vector and its error for each one to `output.txt`.

## 🧬 Algorithm

| Step | Implementation |
|---|---|
| **Encoding** | Real-valued chromosome `[a₀, a₁, …, a_d]`: *d* + 1 `long double` genes, initialised uniformly in **[−10, 10]** |
| **Objective** | MSE = (1/n) · Σ (P(xᵢ) − yᵢ)², with P(x) = a₀ + a₁x + … + a_d·xᵈ |
| **Fitness** | 1 / MSE (higher is better) |
| **Population** | 40 chromosomes, 20 offspring per generation |
| **Selection** | **Tournament**: the population is sorted by fitness, and each of the 20 tournaments draws 20 candidates at random (with replacement) from ranks 1–38 and compares their fitness |
| **Crossover** | **Single-point (tail swap)**: every pair of offspring is crossed with probability `Pc = 0.5`; a cut *k* ∈ [0, *d* − 2] is drawn and genes *k*…*d* are swapped |
| **Mutation** | **Non-uniform**, per gene with probability `Pm = 0.05`; the step shrinks as the generation count *t* approaches *T* |
| **Replacement** | **Elitist**: the population is sorted by fitness and the 20 offspring take the place of half of it, so the other half survives unchanged |
| **Termination** | 100 generations per dataset |

### One generation

```mermaid
flowchart LR
    I["Initialise 40 chromosomes<br/>genes in [−10, 10]"] --> E["Evaluate<br/>fitness = 1 / MSE"]
    E --> S["Tournament selection<br/>20 offspring"]
    S --> C["Single-point crossover<br/>Pc = 0.5"]
    C --> M["Non-uniform mutation<br/>Pm = 0.05"]
    M --> R["Elitist replacement"]
    R -- "100 generations" --> E
    R --> O["Coefficients and MSE<br/>to output.txt"]
```

### Non-uniform mutation

For each gene selected for mutation, the lower and upper bounds `L` and `U` are the smallest and largest genes of the same chromosome:

```text
r ~ U(0, 1)
if r ≤ 0.5:  y = gene − L,   gene' = gene − Δ(t, y)
else:        y = U − gene,   gene' = gene + Δ(t, y)

Δ(t, y) = y · (1 − r^((1 − t/T)^b)),   T = 100, b = 2
```

Early on, Δ can cover the whole distance to the bound (exploration). As *t* approaches *T* the exponent goes to 0, so Δ shrinks towards 0 and the search turns into fine-tuning around the current solutions.

## 📥 Input / 📤 Output

The program reads `input.txt` from the working directory:

```text
1          ← number of datasets
4 2        ← number of points, polynomial degree
1 5        ← x y
2 8
3 13
4 20
```

These four points lie exactly on y = x² + 4, so the ideal answer is `[4, 0, 1]`. The sample file [`cmake-build-debug/input.txt`](cmake-build-debug/input.txt) holds **5 datasets**: the same **64 points** (x = 0.0 to 6.3 in steps of 0.1) fitted with polynomials of degree **3, 5, 6, 4 and 10**.

For each dataset, `output.txt` receives the coefficients (a₀ first, 2 decimals) and the error:

```text
Testcase 1:
The Coefficients: [ a0 , a1 , a2 , a3 ]
Mean Square Error: <value>
```

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C++20 |
| **Build** | CMake, CLion |
| **Concepts** | Real-coded genetic algorithm, Tournament selection, Single-point crossover, Non-uniform mutation, Elitist replacement, Mean squared error |

## 📁 Project Structure

```text
Curve-Fitting
├── main.cpp               # Chromosome (genes, MSE, fitness) and GA (selection, crossover, mutation, elitism)
├── CMakeLists.txt         # C++20, target curveFitting
└── cmake-build-debug/
    └── input.txt          # sample datasets (5 × 64 points)
```

## 🚀 Getting Started

```bash
git clone https://github.com/KhaledAshrafH/Curve-Fitting.git
cd Curve-Fitting
g++ -std=c++20 -O2 main.cpp -o curve_fitting
cp cmake-build-debug/input.txt .
./curve_fitting            # writes output.txt
```

With CMake: `cmake -B build && cmake --build build`, then run `build/curveFitting` from the folder that contains `input.txt`. With the `-O2` build, a run over the five sample datasets takes about 25 s on one core.

Tune the GA with the constants at the top of `main.cpp`:

```cpp
const int    populationSize = 40, numOfIterations = 100;
const double Pc = 0.5, Pm = 0.05;
```

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
