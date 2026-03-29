Here is the README.md content:

---

```markdown
# MVC-MLP-25I0006

## Multilayer Perceptron — From Scratch Implementation

**Student:** Muhammad Arqam Ghayour
**Roll No:** 25I-0006
**Section:** AI-C
**Course:** Artificial Neural Networks
**Institution:** National University of Computer and Emerging Sciences (FAST-NUCES)

---

## Project Overview

This repository contains the complete implementation of a Multilayer Perceptron (MLP)
built entirely from scratch using NumPy, without any deep learning framework.
The project was developed as part of the MVC (Manual Verification and Coding) project
for the Artificial Neural Networks course. Every mathematical operation — forward
propagation, loss computation, backpropagation, and weight updates — was first derived
manually by hand before being translated into Python code.

---

## Model Architecture

| Layer   | Type       | Neurons | Activation |
|---------|------------|---------|------------|
| Layer 0 | Input      | 784     | —          |
| Layer 1 | Hidden 1   | 128     | Sigmoid    |
| Layer 2 | Hidden 2   | 64      | Sigmoid    |
| Layer 3 | Output     | 10      | Sigmoid    |

---

## Dataset

**MNIST** — 70,000 grayscale images of handwritten digits (0–9), each of size 28×28 pixels.
- Training set: 60,000 images
- Test set: 10,000 images
- Pixel values normalised from [0, 255] to [0, 1]
- Labels converted to one-hot encoded vectors of length 10

---

## Training Configuration

| Hyperparameter        | Value       |
|-----------------------|-------------|
| Learning Rate (η)     | 0.1         |
| Batch Size            | 32          |
| Epochs                | 20          |
| Weight Initialisation | [-0.5, 0.5] |
| Bias Initialisation   | 0           |
| Random Seed           | 42          |

---

## Results

| Metric         | Value   |
|----------------|---------|
| Test Accuracy  | 97.94%  |
| Final MSE Loss | 0.0005  |

---

## Repository Structure

```
mvc-mlp-25I0006/
│
├── src/
│   └── task7.ipynb          # Jupyter Notebook with all cells executed
│
├── data/
│   └── mnist.npz            # MNIST dataset file
│
├── report/
│   └── report.pdf           # Compiled LaTeX report (Springer LNCS)
│
└── README.md
```

---

## How to Run

1. Clone the repository
2. Ensure the following packages are installed:
   ```
   pip install numpy matplotlib notebook
   ```
3. Place `mnist.npz` in the `data/` directory
4. Open `src/task7.ipynb` in Jupyter Notebook or VS Code
5. Run all cells in order

---

## Implementation Details

The notebook implements five core functions using NumPy only:

- `sigmoid(z)` — Sigmoid activation with overflow clipping
- `forward_pass(...)` — Layer-by-layer forward computation
- `mse_loss(...)` — Mean Squared Error loss
- `backpropagation(...)` — Delta-based gradient computation
- `update_weights(...)` — Gradient descent weight update

PyTorch was not used for training. It may only be used optionally to verify gradient correctness.
```
