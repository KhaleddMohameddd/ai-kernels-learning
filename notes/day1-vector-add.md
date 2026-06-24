
# Day 1 - Vector Add CUDA Kernel

Today I learned:

- `__global__` means a function runs on the GPU.
- `h_` means host memory, CPU memory.
- `d_` means device memory, GPU memory.
- `cudaMalloc` creates memory on the GPU.
- `cudaMemcpy` copies data between CPU and GPU.
- `threadIdx.x` is the thread number inside a block.
- `blockIdx.x` is the block number.
- `blockDim.x` is the number of threads per block.
- `kernel<<<blocks, threads>>>` launches a GPU kernel.

The kernel does:

C[i] = A[i] + B[i]
