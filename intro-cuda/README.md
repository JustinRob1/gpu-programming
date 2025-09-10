# CUDA GPU Architecture and Parallel Programming

## Summary

This lab explores the fundamentals of CUDA programming and GPU architecture. The main objective is to understand how threads, blocks, and streaming multiprocessors (SMs) are organized and scheduled on a GPU, and to measure the performance of parallel computations. The provided code queries the GPU for its hardware properties, launches a simple parallel kernel, and reports timing and hardware utilization details.

## Problem Description

The problem focuses on:
- Understanding GPU hardware properties (e.g., number of SMs, warp size, memory sizes).
- Launching CUDA kernels with different block and thread configurations.
- Measuring and analyzing the execution time and hardware utilization for different configurations.
- Answering conceptual questions about memory allocation and parallelism in C/CUDA.

## Assumptions

- The code is intended to be run in a Jupyter notebook environment with GPU support (e.g., Google Colab).
- The system has CUDA and the required drivers installed.
- The Tesla T4 GPU is used, but the code should work on other CUDA-capable GPUs with possible minor adjustments.

## How to Run

1. Open `Lab1.ipynb` in Jupyter Notebook or Google Colab.
2. Ensure the runtime is set to use a GPU (in Colab: Runtime > Change runtime type > Hardware accelerator: GPU).
3. Run each cell in order. The notebook will:
   - Check the CUDA compiler version.
   - Install and load the `nvcc4jupyter` plugin.
   - Compile and execute the CUDA C++ code using the `%%cu` cell magic.
   - Output GPU properties and kernel execution results.


## File Descriptions

- **Lab1.ipynb**  
  The main Jupyter notebook containing explanations, code cells for setup, and the CUDA C++ kernel. It guides you through querying GPU properties, running the kernel, and interpreting the results.

- **Lab1Results.txt**  
  Output logs from running the CUDA kernel, including GPU properties, timing information, and per-block execution details.
