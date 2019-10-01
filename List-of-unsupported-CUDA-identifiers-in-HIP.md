This is the current list of CUDA identifiers in QUDA that is not supported using the `hip/1.5-cuda10` and `cuda/10.1.168` on SUMMIT login nodes

| Identifier | Type | Description | 
| -----| ----- | --- |
| cudaMallocManaged | Runtime API | [link](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__MEMORY.html#group__CUDART__MEMORY_1gd228014f19cc0975ebe3e0dd2af6dd1b) |
| cudaDeviceGetP2PAttribute | Runtime API | [link](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__DEVICE.html#group__CUDART__DEVICE_1gc63e5bf168e53b2daf71904eab048fa9) |
| cudaDevP2PAttrPerformanceRank | Runtime DataType | [link](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html#group__CUDART__TYPES_1gg2f597e2acceab33f60bd61c41fea0c1bdca8430f659738ac2ebfbfc4e0899d3b) |
| cuGetErrorString | Driver API | [link](https://docs.nvidia.com/cuda/archive/9.0/cuda-driver-api/group__CUDA__ERROR.html#group__CUDA__ERROR_1g72758fcaf05b5c7fac5c25ead9445ada) |
| cuPointerGetAttributes | Driver API | [link](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__UNIFIED.html#group__CUDA__UNIFIED_1gf65e9ea532e311dd049166e4894955ad) |
| cuGetErrorName | Driver API | [link](https://docs.nvidia.com/cuda//cuda-driver-api/group__CUDA__ERROR.html#group__CUDA__ERROR_1g2c4ac087113652bb3d1f95bf2513c468) |
| CUpointer_attribute | Driver Enum | [link](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__TYPES.html#group__CUDA__TYPES_1gc2cce590e35080745e72633dfc6e0b60) |
| cublas<t>getrfBatched() | BLAS-like Extension | [link](https://docs.nvidia.com/cuda/cublas/index.html#cublas-lt-t-gt-getrfbatched) |
| cublas<t>getriBatched() | BLAS-like Extension | [link](https://docs.nvidia.com/cuda/cublas/index.html#cublas-lt-t-gt-getrfbatched) |
| cudaMemoryType | Enum | [link](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html#group__CUDART__TYPES_1g13de56a8fe75569530ecc3a3106e9b6d) |
| cudaFuncAttributeMaxDynamicSharedMemorySize | Enum | [link](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html#group__CUDART__TYPES_1ggc6c537b33d22c871a103f0fda8ac8bbe9d5a5aea324596d0e686f7c416f71c26) |
| cudaFuncAttributePreferredSharedMemoryCarveout | Enum | [link](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html#group__CUDART__TYPES_1ggc6c537b33d22c871a103f0fda8ac8bbe9d5a5aea324596d0e686f7c416f71c26) |
| cudaSharedmemCarveoutMaxShared | Enum | [link](https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html#group__CUDART__TYPES_1ggc6c537b33d22c871a103f0fda8ac8bbe9d5a5aea324596d0e686f7c416f71c26) |
