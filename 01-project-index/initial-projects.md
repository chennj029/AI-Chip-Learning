# Initial Public Project List

This list is intentionally small. The goal is to learn how to read and run projects well, not to collect a large number of repositories.

## P0 Projects

### sysprog21/lkmpg

- URL: https://github.com/sysprog21/lkmpg
- Area: Linux kernel module learning
- Why read it: Modernized Linux Kernel Module Programming Guide with examples for current kernels.
- First questions:
  - What is the minimal structure of a kernel module?
  - How are init and exit functions registered?
  - Which examples are closest to character devices and user-kernel interaction?
- Local run: Best in Ubuntu VM or dedicated Linux environment.

### d0u9/Linux-Device-Driver

- URL: https://github.com/d0u9/Linux-Device-Driver
- Area: Linux device driver examples
- Why read it: Practical driver examples inspired by LDD3-style learning.
- First questions:
  - What is the structure of a basic character driver?
  - Where are file operations registered?
  - How do procfs and ioctl examples work?
- Local run: Best in Ubuntu VM.

### ggml-org/ggml

- URL: https://github.com/ggml-org/ggml
- Area: Tensor library and operator runtime
- Why read it: Compact C/C++ tensor library used by local inference projects.
- First questions:
  - How is a tensor represented?
  - How is a computation graph built and executed?
  - Where are CPU kernels implemented?
- Local run: Good candidate for local build on Windows/WSL/Linux.

### ggml-org/llama.cpp

- URL: https://github.com/ggml-org/llama.cpp
- Area: Local LLM inference runtime
- Why read it: Practical inference stack with model loading, tokenization, backend selection, and execution.
- First questions:
  - What is the minimal inference path?
  - How does it use ggml?
  - How are CPU/GPU backends selected?
- Local run: Good candidate, small model required.

### microsoft/onnxruntime

- URL: https://github.com/microsoft/onnxruntime
- Area: Production inference runtime
- Why read it: Larger industrial runtime with execution providers, graph optimization, and kernel registry.
- First questions:
  - What is an execution provider?
  - How does a model graph become executable?
  - How are operator kernels registered and selected?
- Local run: Read first. Build later only if needed.

## P1 Reading Projects

### Mesa

- URL: https://gitlab.freedesktop.org/mesa/mesa
- Area: UMD graphics stack
- Read for: Userspace driver architecture and DRM interaction.

### libdrm

- URL: https://gitlab.freedesktop.org/mesa/drm
- Area: Userspace DRM API library
- Read for: How userspace talks to DRM/KMS kernel drivers.

### ROCm

- URL: https://github.com/ROCm/ROCm
- Area: GPU compute software stack
- Read for: High-level map of driver, runtime, compiler, and libraries.

### oneDNN

- URL: https://github.com/uxlfoundation/oneDNN
- Area: Operator library
- Read for: Primitive, memory descriptor, matmul, convolution, CPU/GPU backend concepts.

### Apache TVM

- URL: https://github.com/apache/tvm
- Area: ML compiler
- Read for: Graph-to-kernel lowering, scheduling, codegen, and backend concepts.
