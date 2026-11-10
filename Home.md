pFaces is a generic, cloud-ready, multi-compute-platform accelerator for parallel programs. It models a heterogeneous compute environment, as shown in the next figure. A hardware configuration (HWC) is a network of compute nodes (CN), where each compute node contains one or more compute devices. Compute devices execute the kernels of pFaces and can have various types—for example, a multi-core CPU, a GPU, or a hardware accelerator (HWA) card. Each compute device contributes one or more processing elements (PE), such as CPU cores or GPU compute units, and each PE can run one or more threads of serial instructions.

<p align="center">
  <img src="https://raw.githubusercontent.com/parallall/pFaces/master/images/pfaces_hetro_model.png" alt="pFaces heterogeneous compute model" />
</p>

pFaces provides an acceleration engine that accepts kernels representing the algorithm to be accelerated. Users develop kernels in C++ and OpenCL using the bundled pFaces SDK (`pfaces-sdk`), independently of the pFaces runtime binary. Once built, a kernel is passed to pFaces as a loadable shared library (`.driver` / `.dll` / `.dylib` plugin) and executed across the HWC. Users can control kernel behavior via text configuration files (`.cfg`) without modifying or recompiling the kernel binary. The following figure illustrates the main components inside pFaces for loading a kernel and executing it on the HWC.

<p align="center">
  <img src="https://raw.githubusercontent.com/parallall/pFaces/master/images/pfaces_structure.png" alt="pFaces internal architecture" />
</p>

## Features of pFaces

  - A task-independent engine enabling extensible usage and automated acceleration of compute-intensive algorithms.
  - Implements a hybrid MPI/OpenCL model targeting non-uniform clusters of heterogeneous parallel compute devices, including CPUs, GPUs, and hardware accelerators.
  - Automated identification and utilization of node-level computation power and memory matching the case under acceleration, including on-the-fly kernel auto-tuning (`-t` / `-ta`).
  - Automated online compilation of OpenCL source kernels to match and utilize the underlying hardware features of executing devices.
  - Customizable logging and profiling engine.
  - Native cross-platform support for Linux (`x86_64` and `aarch64` / ARM64), macOS (`arm64` / Apple Silicon), and Windows.

pFaces is intended to be a commercial acceleration ecosystem.
Pre-built releases of pFaces (`v1.5`) ship with a demo license carrying the following limitations:
  - Running within a single compute node (distributed multi-node MPI execution is disabled).
  - Targeting a single CPU or GPU device per run (combining multiple devices and targeting dedicated hardware accelerators via `-H` are disabled, and the targeted device may have at most 50 processing elements / compute units).
  - Pre-built binaries are provided on the [GitHub Releases](https://github.com/parallall/pFaces/releases) page for Linux (`x86_64` and `aarch64`), macOS (`arm64`), and Windows.

Interested users and developers can request exclusive EULA-covered access to a full version by contacting [M. Khaled Mahmoud](https://github.com/mkhaled87).

# Kernels in pFaces

Kernels in pFaces are developed in C++ and renderable OpenCL using pFaces SDK APIs (`pfaces-sdk`). Any existing OpenCL kernel function can be wrapped to run within pFaces.

The C++ driver coordinates OpenCL kernel execution, implements task-parallel host routines using threads, and communicates with the pFaces runtime. It can also specialize/render OpenCL kernel templates at runtime based on user-supplied configuration files.

The OpenCL code implements the data-parallel tasks. After loading the kernel driver and rendering its OpenCL sources, pFaces compiles the OpenCL kernels on-the-fly for the selected hardware devices and executes the scheduled list of host task-parallel jobs, device data-parallel jobs, and cross-device synchronization points. During execution, pFaces collects timing and data-transfer metrics and prints a profiling report upon completion.

The following figure outlines the execution flow of a generic parallel program orchestrated through pFaces. All blocks represent API calls and runtime actions handled through pFaces.

<p align="center">
  <img src="https://raw.githubusercontent.com/parallall/pFaces/master/images/generic_parallel_program.png" alt="Generic parallel program execution flow in pFaces" />
</p>
