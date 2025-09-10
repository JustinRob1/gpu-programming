# Parallel Reduction with CUDA

## Summary

This lab explores the implementation and optimization of parallel reduction (sum) algorithms on the GPU using CUDA. The lab demonstrates two approaches:
1. **Simple Reduction Kernel**: A straightforward implementation of parallel reduction using shared memory.
2. **Optimized Reduction Kernel**: An improved version that reduces memory access and synchronization overhead for better performance.

The lab compares the performance and correctness of both approaches across multiple test cases, highlighting the impact of memory access patterns, synchronization, and parallelization strategies.

## Problem Description

Given an input array of floating-point numbers, the task is to compute the sum (reduction) using CUDA. The lab requires:
- Implementing a simple reduction kernel using shared memory.
- Implementing an optimized reduction kernel with improved memory access and fewer synchronizations.
- Measuring and comparing the execution time and accuracy of both versions.
- Answering questions about floating-point operations, memory accesses, and synchronization.

## Assumptions

- The code is designed to run in a Jupyter notebook environment (e.g., Google Colab) with GPU support.
- CUDA toolkit and drivers are installed and accessible.
- The dataset (input arrays and expected outputs) is automatically downloaded and unzipped by the notebook.
- The notebook uses the `nvcc4jupyter` plugin to compile and run CUDA code within notebook cells.

## How to Run

1. Open `Lab7.ipynb` in Jupyter Notebook or Google Colab.
2. Ensure the runtime is set to use a GPU (in Colab: Runtime > Change runtime type > Hardware accelerator: GPU).
3. Run each cell in order:
    - The notebook will install required tools, download the dataset, and set up the environment.
    - Source code for each version (`lab7-SIMPLE.cu` for the simple kernel, `lab7-OPT.cu` for the optimized kernel) is written and compiled.
    - Each version is executed, and results are saved to output files.
    - Timing and correctness results are printed and saved to `Lab7SIMPLE.txt` and `Lab7OPT.txt`.

## File Descriptions

- **Lab7.ipynb**: Main notebook containing code, explanations, and instructions for the exercise.
- **lab7-SIMPLE.cu**: CUDA source file for the simple reduction kernel.
- **lab7-OPT.cu**: CUDA source file for the optimized reduction kernel.
- **Lab7SIMPLE.txt**: Output and timing results for the simple kernel implementation.
- **Lab7OPT.txt**: Output and timing results for the optimized kernel implementation.
- **Questions.txt**: Answers to conceptual questions about floating-point operations, memory accesses, and synchronization.

## Notes

- The optimized kernel demonstrates improved performance over the simple version, especially for large input sizes, by reducing global memory accesses and synchronization.
- Each implementation is tested for correctness by comparing the output to reference results.
