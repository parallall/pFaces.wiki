## Kernels & Ecosystem Tools

The following open-source projects use pFaces for parallel acceleration and demonstrate how kernels and drivers are built with `pfaces-sdk`:

- **[AMYTISS](https://github.com/mkhaled87/pFaces-AMYTISS)**: A pFaces kernel for parallel automated controller synthesis of large-scale stochastic systems.
- **[PIRK](https://github.com/mkhaled87/pFaces-PIRK)** *(originally developed at [alexdevonport/pfaces-pirk](https://github.com/alexdevonport/pfaces-pirk))*: A parallel utility for computing interval over-approximations of reachable sets for continuous-time nonlinear control systems.
- **[OmegaThreads](https://github.com/mkhaled87/pFaces-OmegaThreads)**: Parallel reactive synthesis from Linear Temporal Logic (ω-regular specifications).
- **[SymbolicControl](https://github.com/mkhaled87/pFaces-SymbolicControl)**: Parallel automated symbolic abstraction and controller synthesis (including sparsity-aware fixed-point synthesis) for nonlinear dynamical systems.
- **[pFacesExamples](https://github.com/parallall/pFacesExamples)**: Kickstart example kernels and minimal C++/OpenCL driver templates for learning pFaces.

## Case Studies

The following case studies demonstrate pFaces accelerating the kernels above on real-world benchmarks:

- [Symbolic control goes real-time](Case-Studies:-Symbolic-control-goes-real-time)
