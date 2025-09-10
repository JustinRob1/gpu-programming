# CUDA Image Convolution with Global and Shared Memory

## Summary

This lab explores the implementation and optimization of 2D image convolution using CUDA. The exercise demonstrates two approaches:
1. **Global Memory Version**: A CUDA kernel that performs convolution using only global memory.
2. **Tiled (Shared Memory) Version**: An optimized CUDA kernel that leverages shared memory tiling to improve performance.

The lab compares the performance and correctness of both approaches on a set of test images, highlighting the impact of memory access patterns and parallelization strategies on GPU computation.

## Problem Description

Given an input image and a convolution mask (filter), the task is to compute the convolution of the image using CUDA. The lab requires:
- Implementing a global memory version of the convolution kernel.
- Implementing a tiled (shared memory) version of the convolution kernel.
- Measuring and comparing the execution time and accuracy of both versions.
- Saving the output images and reporting the results.

## Assumptions

- The code is designed to run in a Jupyter notebook environment (e.g., Google Colab) with GPU support.
- CUDA toolkit and drivers are installed and accessible.
- The dataset (test images and masks) is automatically downloaded and unzipped by the notebook.
- The notebook uses the `nvcc4jupyter` plugin to compile and run CUDA code within notebook cells.

## How to Run

1. Open `Lab6.ipynb` in Jupyter Notebook or Google Colab.
2. Ensure the runtime is set to use a GPU (in Colab: Runtime > Change runtime type > Hardware accelerator: GPU).
3. Run each cell in order:
    - The notebook will install required tools, download the dataset, and set up the environment.
    - Source code for each version (`lab6-GLOBALM.cu` for global memory, `lab6-TILED.cu` for shared memory) is written and compiled.
    - Each version is executed, and results are saved to output files.
    - Timing and correctness results are printed and saved to `Lab6GlobalM.txt` and `Lab6Tiled.txt`.

## File Descriptions

- **Lab6.ipynb**: Main notebook containing code, explanations, and instructions for the exercise.
- **lab6-GLOBALM.cu**: CUDA source file for the global memory convolution version.
- **lab6-TILED.cu**: CUDA source file for the tiled/shared memory convolution version.
- **Lab6GlobalM.txt**: Output and timing results for the global memory implementation.
- **Lab6Tiled.txt**: Output and timing results for the tiled/shared memory implementation.

## Notes

- The tiled (shared memory) version demonstrates improved performance over the global memory version, especially for larger images, by reducing redundant global memory accesses.
- Each implementation is tested for correctness by comparing the output to reference images.
- The results illustrate the importance of memory hierarchy and access patterns in GPU programming.