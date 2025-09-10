# Parallel Histogram Computation with CUDA

## Summary

This program explores the implementation and optimization of histogram computation on the GPU using CUDA. The exercise demonstrates two approaches:
1. **Global Memory Version**: A baseline CUDA kernel that computes the histogram using only global memory.
2. **Shared Memory Version**: An optimized CUDA kernel that leverages shared memory to reduce contention and improve performance.

The program compares the performance and correctness of both approaches across multiple test cases, highlighting the impact of memory access patterns and parallelization strategies.

## Problem Description

Given an input array of unsigned integers, the task is to compute a histogram with a fixed number of bins (4096). The histogram counts the frequency of each value in the input array. The program requires:
- Implementing a global memory version of the histogram kernel.
- Implementing a shared memory (private copy) version of the histogram kernel.
- Measuring and comparing the execution time of both versions.
- Verifying correctness by comparing the output to reference results.

## Assumptions

- The code is designed to run in a Jupyter notebook environment (e.g., Google Colab) with GPU support.
- CUDA toolkit and drivers are installed and accessible.
- The dataset is automatically downloaded and unzipped by the notebook.
- The notebook uses the `nvcc4jupyter` plugin to compile and run CUDA code within notebook cells.

## How to Run

1. Open `Lab5.ipynb` in Jupyter Notebook or Google Colab.
2. Ensure the runtime is set to use a GPU (in Colab: Runtime > Change runtime type > Hardware accelerator: GPU).
3. Run each cell in order:
    - The notebook will install required tools, download the dataset, and set up the environment.
    - Source code for each version (`lab5-BASE.cu` for global memory, `lab5-PRIVATE.cu` for shared memory) is written and compiled.
    - Each version is executed, and results are saved to output files.
    - Timing and correctness results are printed and saved to `Lab5BASE.txt` and `Lab5PRIVATE.txt`.

## File Descriptions

- **Lab5.ipynb**: Main notebook containing code, explanations, and instructions for the exercise.
- **lab5-BASE.cu**: CUDA source file for the global memory histogram version.
- **lab5-PRIVATE.cu**: CUDA source file for the shared memory histogram version.
- **Lab5BASE.txt**: Output and timing results for the global memory implementation.
- **Lab5PRIVATE.txt**: Output and timing results for the shared memory implementation.

## Notes

- The shared memory version demonstrates significant speedup over the global memory version, especially for large input sizes, by reducing atomic contention.
- Each implementation is tested for correctness by comparing the output to reference results.
- The results illustrate the importance of memory hierarchy and access patterns in GPU programming.