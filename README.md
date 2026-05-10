<div align="center">

```
 ███╗   ██╗██╗   ██╗███╗   ███╗██████╗ ██╗   ██╗
 ████╗  ██║██║   ██║████╗ ████║██╔══██╗╚██╗ ██╔╝
 ██╔██╗ ██║██║   ██║██╔████╔██║██████╔╝ ╚████╔╝
 ██║╚██╗██║██║   ██║██║╚██╔╝██║██╔═══╝   ╚██╔╝
 ██║ ╚████║╚██████╔╝██║ ╚═╝ ██║██║        ██║
 ╚═╝  ╚═══╝ ╚═════╝ ╚═╝     ╚═╝╚═╝        ╚═╝
```

### The Complete Starter Notebook
*Numerical computing with Python's most powerful array library*

---

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-013243?style=flat-square)

</div>

---

## ◈ Overview

`numpy_starter.ipynb` is a hands-on, zero-to-hero Jupyter notebook covering the full NumPy essentials — from creating your first array all the way to linear algebra and real-world data pipelines. Every concept is demonstrated with clean, runnable code cells and inline explanations.

---

## ◈ What's Inside

```
numpy_starter.ipynb
│
├── 1️⃣  Importing NumPy            np.__version__ and setup
├── 2️⃣  Creating Arrays            np.array, zeros, ones, full, eye, arange, linspace
├── 3️⃣  Array Attributes           shape, ndim, size, dtype, itemsize
├── 4️⃣  Indexing & Slicing         basic, 2D, boolean masking, fancy indexing
├── 5️⃣  Array Operations           element-wise math, ufuncs, sin/cos/exp/log/sqrt
├── 6️⃣  Broadcasting               scalar, 1D+2D, column vector, outer products
├── 7️⃣  Statistical Functions       min, max, mean, median, std, var, percentiles
├── 8️⃣  Reshaping & Stacking        reshape, flatten, ravel, T, vstack, hstack, split
├── 9️⃣  Linear Algebra              matmul, det, inv, eig, solve, L1/L2 norms
├── 🔟  Random Module               rand, randn, randint, distributions, shuffle
└── 🎯  Bonus Mini Project          Simulated exam scores → weighted grades pipeline
```

---

## ◈ Quick Start

### Requirements

```
python  >= 3.8
numpy   >= 1.24
jupyter >= 1.0
```

### Installation & Launch

```bash
# 1. Clone the repo
git clone https://github.com/your-username/numpy-starter.git
cd numpy-starter

# 2. Install dependencies
pip install numpy jupyter

# 3. Open the notebook
jupyter notebook numpy_starter.ipynb
```

---

## ◈ Concepts at a Glance

### Array Creation

```python
import numpy as np

np.array([1, 2, 3])          # From list
np.zeros((2, 3))             # All zeros
np.ones((2, 3))              # All ones
np.arange(0, 10, 2)         # [0 2 4 6 8]
np.linspace(0, 1, 5)        # 5 evenly spaced points
np.eye(3)                    # 3x3 identity matrix
```

### Indexing & Boolean Masking

```python
arr = np.array([3, 15, 7, 22, 1, 18, 9])

arr[arr > 10]          # [15 22 18]   boolean mask
arr[arr % 2 == 0]      # [22 18]      even numbers only
arr[[0, 2, 4]]         # [3  7  1]    fancy indexing
matrix[:, 2]           # entire column
matrix[0:2, 0:2]       # sub-matrix slice
```

### Broadcasting

```python
matrix = np.ones((3, 4))
row    = np.array([1, 2, 3, 4])
matrix + row             # row added to EVERY row of matrix

col = np.array([[1], [2], [3]])   # shape (3,1)
row = np.array([10, 20, 30, 40]) # shape (4,)
col + row                         # outer sum, result shape (3,4)
```

### Linear Algebra

```python
A = np.array([[2, 1], [5, 3]])

A @ B                  # matrix multiplication
np.linalg.det(A)       # determinant
np.linalg.inv(A)       # inverse
np.linalg.eig(A)       # eigenvalues & eigenvectors
np.linalg.solve(A, b)  # solve linear system Ax = b
np.linalg.norm(v)      # L2 norm
```

### Random Module

```python
np.random.seed(42)                               # reproducibility
np.random.rand(5)                                # uniform [0, 1)
np.random.randn(5)                               # standard normal
np.random.randint(1, 101, size=5)                # random integers
np.random.normal(loc=70, scale=12, size=(50,3)) # normal distribution
np.random.choice(['a','b','c'], size=5)          # random sampling
```

---

## ◈ Bonus Project — Exam Score Pipeline

The final section simulates a complete mini data pipeline:

```
50 students  x  3 subjects  →  normal distribution scores
      ↓
Weighted average  (Math 40% · Science 35% · English 25%)
      ↓
Top 5 leaderboard  +  Grade distribution (A / B / C / D)
```

Covers: `np.random.normal`, `.clip()`, `@` operator, `np.argsort`, `np.select`, `np.unique`.

---

## ◈ Cheatsheet

| Task | Code |
|---|---|
| Create array | `np.array([1, 2, 3])` |
| Zeros / Ones | `np.zeros((m,n))` / `np.ones((m,n))` |
| Range | `np.arange(start, stop, step)` |
| Evenly spaced | `np.linspace(start, stop, n)` |
| Shape | `arr.shape` |
| Reshape | `arr.reshape(m, n)` |
| Transpose | `arr.T` |
| Slice | `arr[start:stop:step]` |
| Boolean mask | `arr[arr > 5]` |
| Math ops | `+` `-` `*` `/` `**` — all element-wise |
| Dot product | `A @ B` or `np.dot(A, B)` |
| Statistics | `np.mean` `np.std` `np.sum` `np.min` `np.max` |
| Sort | `np.sort(arr)` / `np.argsort(arr)` |
| Random | `np.random.rand()` `np.random.randn()` `np.random.randint()` |

---

## ◈ Resources

- 📖 [NumPy Official Docs](https://numpy.org/doc/stable/)
- 📘 [NumPy User Guide](https://numpy.org/doc/stable/user/index.html)
- 🎓 [From Python to NumPy — N. Rougier](https://www.labri.fr/perso/nrougier/from-python-to-numpy/)
- 🔬 [Scientific Python Ecosystem](https://scientific-python.org/)

---

## ◈ License

Distributed under the **MIT License**.

---

<div align="center">

*Built with curiosity. Powered by arrays.*

**`∑ · ∏ · ∇ · ∫`**

</div>
