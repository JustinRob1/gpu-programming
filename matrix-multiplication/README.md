# Matrix Multiplication on CPU and GPU 

## Summary

This program explores the implementation and performance comparison of matrix multiplication on both CPU and GPU using CUDA. The exercise demonstrates three approaches:
1. **CPU Matrix Multiplication**: A standard C implementation.
2. **GPU Matrix Multiplication (Global Memory)**: A CUDA kernel that uses only global memory.
3. **GPU Matrix Multiplication (Tiled/Shared Memory)**: An optimized CUDA kernel that leverages shared memory tiling for improved performance.

The goal is to understand the impact of memory access patterns and parallelization on computational efficiency, and to compare the results and timings of each approach.

## Problem Description

Given two input matrices, the task is to compute their product using three different methods:
- A CPU-based implementation.
- A CUDA kernel using only global memory.
- A CUDA kernel using shared memory tiling.

The notebook guides you through compiling and running each version, and collecting timing and correctness results for a variety of test cases.

## Assumptions

- The code is designed to run in a Jupyter notebook environment (e.g., Google Colab) with GPU support.
- CUDA toolkit and drivers are installed and accessible.
- The dataset is automatically downloaded and unzipped by the notebook.
- The notebook uses the `nvcc4jupyter` plugin to compile and run CUDA code within notebook cells.

## How to Run

1. Open `Lab4.ipynb` in Jupyter Notebook or Google Colab.
2. Ensure the runtime is set to use a GPU (in Colab: Runtime > Change runtime type > Hardware accelerator: GPU).
3. Run each cell in order:
    - The notebook will install required tools, download the dataset, and set up the environment.
    - Source code for each version (CPU, GPU global memory, GPU tiled/shared memory) is written to `.cc` or `.cu` files.
    - Each version is compiled and executed, and results are saved to output files.
    - Timing and correctness results are printed and saved to `Lab4Results-CPU.txt`, `Lab4Results-GPU.txt`, and `Lab4Results-Tiled.txt`.

## File Descriptions

- **Lab4.ipynb**: Main notebook containing code, explanations, and instructions for the exercise.
- **lab4-CPU.cc**: C source file for CPU matrix multiplication.
- **lab4-GPU.cu**: CUDA source file for GPU matrix multiplication using global memory.
- **lab4-GPU-TILE.cu**: CUDA source file for GPU matrix multiplication using shared memory tiling.
- **Lab4Results-CPU.txt**: Output and timing results for the CPU implementation.
- **Lab4Results-GPU.txt**: Output and timing results for the GPU global memory implementation.
- **Lab4Results-Tiled.txt**: Output and timing results for the GPU tiled/shared memory implementation.
