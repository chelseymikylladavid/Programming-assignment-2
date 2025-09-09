# Programming Assignment 2

## Overview
NumPy array operations and data normalization problems.

## Requirements
- Python 3.x
- NumPy

```bash
pip install numpy
```

## Problems

### Problem 1: 10×10 Matrix
Create a 10×10 matrix of squares (1² to 100²) and extract elements divisible by 3.

**Code:**
```python
import numpy as np

arr = np.arange(1, 101)**2
A = arr.reshape(10, 10)
div_by_3 = A[A % 3 == 0]
np.save("div_by_3.npy", div_by_3)
```

### Problem 2: Normalization
Normalize a random 5×5 array using Z = (X - mean) / std

**Code:**
```python
import numpy as np

np.random.seed(42)
X = np.random.rand(5, 5)
mean_X = np.mean(X)
std_X = np.std(X)
X_normalized = (X - mean_X) / std_X
np.save('X_normalized.npy', X_normalized)
```

## Files Generated
- `div_by_3.npy` - Elements divisible by 3
- `X_normalized.npy` - Normalized array

## Usage
Run the Jupyter notebook:
```bash
jupyter notebook ProgrammingAssignment2.ipynb
```
