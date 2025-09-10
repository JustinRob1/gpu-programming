# Parallel 2D Scan (Prefix Sum) with CUDA

## Summary

This lab focuses on implementing and optimizing a parallel 2D scan (prefix sum) algorithm using CUDA. The lab demonstrates how to perform an exclusive scan across both rows and columns of a matrix, leveraging CUDA kernels, shared memory, and efficient memory access patterns. The solution includes both the main implementation and a reference solution for comparison.

## Problem Description

Given a 2D matrix, the goal is to compute the exclusive prefix sum (scan) along both rows and columns using CUDA. The lab involves:
- Implementing a parallel scan (prefix sum) for each row of the matrix.
- Transposing the matrix to perform a scan along columns (which become rows after transposition).
- Transposing the matrix back to its original orientation.
- Measuring and reporting the performance and correctness of the implementation.

## Assumptions

- The code is designed to run in a Jupyter notebook environment (e.g., Google Colab) with GPU support.
- CUDA toolkit and drivers are installed and accessible.
- The dataset (input matrices and reference outputs) is automatically downloaded and unzipped by the notebook.
- The notebook uses the `nvcc4jupyter` plugin to compile and run CUDA code within notebook cells.

## How to Run

1. Open `Lab8.ipynb` or `Lab8_Sol.ipynb` in Jupyter Notebook or Google Colab.
2. Ensure the runtime is set to use a GPU (in Colab: Runtime > Change runtime type > Hardware accelerator: GPU).
3. Run each cell in order:
    - The notebook will install required tools, download the dataset, and set up the environment.
    - CUDA code for the 2D scan is written to `lab8-SCAN.cu` and compiled.
    - The executable is run to perform the scan and output results.
    - Timing and correctness results are printed and saved to `Lab8SCAN.txt`.

## File Descriptions

- **Lab8.ipynb**: Main notebook containing code, explanations, and instructions for the exercise.
- **lab8-SCAN.cu**: CUDA source file implementing the 2D scan algorithm.
- **Lab8SCAN.txt**: Output and timing results from running the CUDA program.
