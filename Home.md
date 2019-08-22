pFaces is a generic Cloud-ready multi-compute-platform ecosystem for accelerating parallel algorithms. 
The main features of pFaces are:

- Highly-extensible task-independent acceleration engine for automated acceleration of any parallelizable compute-intensive algorithm.
- Implements a hybrid MPI/OpenCL model targeting non-uniform clusters of heterogeneous platforms, for which CPUs, GPUs and - HW-accelerators are considered as sub compute nodes.
- Automated identification and utilization of node-level computation-power and memory-matching for the case under acceleration.
- Supports automated online compilation of source kernels to match and utilize the features of underlying processing power of executing devices.
- Easy to customize logging engine.
- Native support for Linux, Windows and MacOS (32bits and 64bits).

pFaces is a commercial acceleration ecosystem. We provide a demo version of it with the following limited functionalities:

- Running within a single compute-node. This means: you cannot use this demo version of pFaces within a cluster of multiple interconnected machines. Actually, you can only work with the HW configurations we specify in the test-drive version.
- Working with available kernels only. This means: you cannot develop your own logic.

## Acknowledgments

We gratefully acknowledge the support of Intel, Xilinx, NVIDIA, and Amazon corporations. Some of the used HW configurations to test pFaces were donated by NVIDIA Corporation. Many FPGA boards (e.g., DE10-Pro) were donated by Intel Corporation to test the tool on FPGA boards. A paid access to Amazon-AWS for testing the tool on an EC2-F1 instance was provided by Xilinx Corporation. Many tests on the HW configurations in Amazon-AWS Cloud were provided through a grant from Amazon.