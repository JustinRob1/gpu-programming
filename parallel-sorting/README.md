# Parallel Sorting: CPU and GPU Radix Sort with CUDA

## Summary

This lab explores the implementation and performance comparison of sorting algorithms on both CPU and GPU using CUDA. The exercise demonstrates:
- A CPU-based sorting implementation using the C++ Standard Library.
- A parallel GPU-based sorting implementation using the Radix Sort algorithm in CUDA.

The goal is to understand the differences in performance and implementation complexity between CPU and GPU sorting, and to analyze the benefits of parallelization for large datasets.

## Problem Description

Given a set of integer arrays, the task is to sort each array using two approaches:
1. **CPU Sort**: Uses the standard C++ `std::sort` function.
2. **GPU Radix Sort**: Implements a parallel Radix Sort algorithm using CUDA, including custom scan and scatter kernels.

The lab measures and compares the execution time and correctness of both approaches across multiple test cases.

## Assumptions

- The code is designed to run in a Jupyter notebook environment (e.g., Google Colab) with GPU support.
- CUDA toolkit and drivers are installed and accessible.
- The dataset (input arrays and reference outputs) is automatically downloaded and unzipped by the notebook.
- The notebook uses the `nvcc4jupyter` plugin to compile and run CUDA code within notebook cells.

## How to Run

1. Open `Lab9.ipynb` in Jupyter Notebook or Google Colab.
2. Ensure the runtime is set to use a GPU (in Colab: Runtime > Change runtime type > Hardware accelerator: GPU).
3. Run each cell in order:
    - The notebook will install required tools, download the dataset, and set up the environment.
    - CPU and GPU sorting code is written to source files and compiled.
    - Each version is executed, and results are saved to output files.
    - Timing and correctness results are printed and saved to `Lab9CPU.txt` and `Lab9RADIX.txt`.

## File Descriptions

- **Lab9.ipynb**: Main notebook containing code, explanations, and instructions for the exercise.
- **Lab9CPU.txt**: Output and timing results for the CPU sorting implementation.
- **Lab9RADIX.txt**: Output and timing results for the GPU Radix Sort implementation.

## Notes

- The GPU Radix Sort implementation demonstrates significant speedup over the CPU version for large input sizes, but may encounter memory limitations for very large arrays.
- Each implementation is tested for correctness by comparing the output to reference results.
- The results illustrate the trade-offs between CPU and GPU approaches for parallel sorting.