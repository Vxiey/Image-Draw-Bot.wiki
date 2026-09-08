# Performance and GPU

Draw Studio can use CPU and optional GPU acceleration for supported workloads.

## CPU

The application can fall back to CPU processing when GPU acceleration is unavailable.

## NVIDIA

CuPy/CUDA acceleration may be used when compatible. A suitable NVIDIA driver is required; the normal source setup does not require a separate system-wide CUDA Toolkit.

## AMD / Intel / NVIDIA

PyOpenCL can use supported OpenCL runtimes supplied by graphics drivers.

## If rendering is slow

- use Fast or Extra Fast
- reduce unnecessary source detail
- use a smaller canvas
- use fills where supported
- avoid Pixel Accurate for short timers
- check CPU/GPU/RAM allocation settings
