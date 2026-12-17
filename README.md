# CSA47 – Deep Learning Laboratory
## Unit 1: Experiments 1–10

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Python IDLE](https://img.shields.io/badge/IDE-Python%20IDLE-yellow)
![Unit 1](https://img.shields.io/badge/Unit-01-success)

A collection of Python programs implemented as part of the **CSA47 – Deep Learning Laboratory**.

This repository contains the first 10 experiments of Unit 1, covering fundamental mathematical and statistical concepts used in Deep Learning.

All programs were written and executed using **Python IDLE**. The corresponding outputs and graph visualizations were also generated using Python IDLE.

---

## 📚 Table of Contents

- [About the Repository](#-about-the-repository)
- [Unit 1 Experiments](#-unit-1-experiments)
- [Technologies Used](#-technologies-used)
- [Installation](#-installation)
- [How to Run](#-how-to-run)
- [Experiment Details](#-experiment-details)
- [Learning Outcomes](#-learning-outcomes)
- [Project Structure](#-project-structure)
- [Author](#-author)

---

## 🎯 About the Repository

Deep Learning relies on mathematical foundations such as linear algebra, probability, statistics, and numerical computation.

This repository demonstrates these fundamental concepts through practical Python implementations.

### Objectives

- Understand vector and matrix operations.
- Perform matrix multiplication and transpose operations.
- Calculate determinants, inverses, and matrix rank.
- Understand eigenvalues and eigenvectors.
- Calculate dot products and cosine similarity.
- Measure Euclidean and Manhattan distances.
- Perform statistical calculations.
- Understand conditional probability.
- Apply Bayes' theorem.
- Generate and visualize probability distributions.

---

## 🧪 Unit 1 Experiments

| Experiment | Title | Concepts |
|---|---|---|
| 01 | Vector Operations | Addition, Subtraction, Scalar Multiplication |
| 02 | Matrix Operations | Matrix Multiplication, Transpose |
| 03 | Matrix Properties | Determinant, Inverse, Rank |
| 04 | Page Ranking | Eigenvalues and Eigenvectors |
| 05 | Similarity Measurement | Dot Product, Cosine Similarity |
| 06 | Distance Measurement | Euclidean and Manhattan Distance |
| 07 | Statistical Operations | Mean, Variance, Standard Deviation |
| 08 | Conditional Probability | Conditional Probability |
| 09 | Medical Diagnosis | Bayes' Theorem |
| 10 | Probability Distribution | Random Sampling and Histogram Visualization |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Programming language |
| Python IDLE | Writing and executing Python programs |
| NumPy | Mathematical and numerical computations |
| Matplotlib | Graph and data visualization |

---

## ⚙️ Installation

### 1. Install Python

Download Python from:

https://www.python.org/downloads/

Python IDLE is included with the standard Python installation.

### 2. Verify Python Installation

Open Command Prompt and execute:

```bash
python --version
```

### 3. Install Required Libraries

Open Command Prompt and execute:

```bash
pip install numpy matplotlib
```

---

## ▶️ How to Run

All experiments were executed using Python IDLE.

Follow these steps:

1. Open Python IDLE.
2. Select **File → Open**.
3. Open the required experiment `.py` file.
4. Select **Run → Run Module** or press `F5`.
5. View the program output in the Python Shell.
6. For Experiment 10, view the generated histogram graph.

---

## 📖 Experiment Details

### Experiment 01 – Vector Operations

**Objective:** To perform basic vector operations using NumPy.

Operations:
- Vector Addition
- Vector Subtraction
- Scalar Multiplication

### Experiment 02 – Matrix Operations

**Objective:** To perform matrix multiplication and transpose operations.

Operations:
- Matrix Multiplication
- Matrix Transpose

### Experiment 03 – Matrix Properties

**Objective:** To calculate important properties of a matrix.

Operations:
- Determinant
- Matrix Inverse
- Matrix Rank
- Invertibility Check

### Experiment 04 – Page Ranking Using Eigenvalues and Eigenvectors

**Objective:** To understand eigenvalues and eigenvectors through a page-ranking example.

Operations:
- Eigenvalue Calculation
- Eigenvector Calculation
- Page Importance Score Calculation

### Experiment 05 – Dot Product and Cosine Similarity

**Objective:** To calculate the similarity between two vectors.

Operations:
- Dot Product
- Vector Magnitude
- Cosine Similarity

### Experiment 06 – Euclidean and Manhattan Distances

**Objective:** To calculate the distance between two points in multidimensional space.

Operations:
- Euclidean Distance
- Manhattan Distance

### Experiment 07 – Statistical Operations

**Objective:** To calculate basic statistical measurements using NumPy.

Operations:
- Mean
- Variance
- Standard Deviation

### Experiment 08 – Conditional Probability

**Objective:** To calculate conditional probabilities using a machine defect example.

Concepts:
- Total Probability
- Conditional Probability
- Probability of a machine being responsible for a defect

### Experiment 09 – Bayes' Theorem for Medical Diagnosis

**Objective:** To apply Bayes' theorem to calculate the probability of a disease given a positive test result.

Concepts:
- Prior Probability
- Sensitivity
- Specificity
- Posterior Probability

### Experiment 10 – Random Samples and Probability Distribution

**Objective:** To generate random samples and visualize their probability distribution.

Operations:
- Random Sampling
- Mean Calculation
- Standard Deviation
- Histogram Visualization

---

## 📂 Project Structure

```text
CSA47-Deep-Learning-Lab/
│
├── Unit-1/
    ├── Exp_01/
    │   ├── Exp_01.py
    │   └── output.png
    │
    ├── Exp_02/
    │   ├── Exp_02.py
    │   └── output.png
    │
    ├── Exp_03/
    │   ├── Exp_03.py
    │   └── output.png
    │
    ├── Exp_04/
    │   ├── Exp_04.py
    │   └── output.png
    │
    ├── Exp_05/
    │   ├── Exp_05.py
    │   └── output.png
    │
    ├── Exp_06/
    │   ├── Exp_06.py
    │   └── output.png
    │
    ├── Exp_07/
    │   ├── Exp_07.py
    │   └── output.png
    │
    ├── Exp_08/
    │   ├── Exp_08.py
    │   └── output.png
    │
    ├── Exp_09/
    │   ├── Exp_09.py
    │   └── output.png
    │
    └── Exp_10/
    │   ├── Exp_10.py
    │   └── output.png
    │
    ├── requirements.txt
    └── README.md
```

### 📌 Folder Contents

| File | Description |
|---|---|
| `Exp_{exp_no}.py` | Python source code for the experiment. |
| `output.png` | Screenshot showing the program output or generated graph. |

Each experiment is written and executed using **Python IDLE**. The output screenshots are also captured from Python IDLE.

### requirements.txt

```text
numpy
matplotlib
```

---

## 🎓 Learning Outcomes

After completing these experiments, students will be able to:

1. Perform vector and matrix operations using NumPy.
2. Understand fundamental linear algebra concepts.
3. Apply eigenvalues and eigenvectors to ranking problems.
4. Measure similarity and distance between vectors.
5. Perform statistical analysis using Python.
6. Understand conditional probability and Bayes' theorem.
7. Generate random samples and visualize probability distributions.

These concepts provide the mathematical foundation for further study of Deep Learning algorithms and neural network architectures.

---

## 👨‍💻 Author

**Shreyan S**

B.Tech – Computer Science and Engineering

**Course:** CSA47 – Deep Learning Laboratory  
**Unit:** Unit 1 – Experiments 1–10

---

## 📌 Repository Information

| Detail | Information |
|---|---|
| Subject Code | CSA47 |
| Subject | Deep Learning Laboratory |
| Unit | Unit 1 |
| Experiments | 1–10 |
| Programming Language | Python |
| Code Editor | Python IDLE |
| Libraries | NumPy, Matplotlib |

---

⭐ If you find this repository useful, consider giving it a star!

**Happy Learning & Happy Coding!** 🚀
