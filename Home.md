pFaces is a generic Cloud-ready, multi-compute-platform accelerator for parallel programs. It considers a heterogenous model of compute platforms, as shown in the next figure. A hardware configuration (HWC) is a network of compute nodes. Compute nodes (CN) are containers of computing of compute devices. compute devices are responsible for running the kernels of pFaces and they can have various types. For example, a compute device can be a CPU with multiple cores, a GPU, or a HW-accelerator card. Each compute device contributes to the HWC by one or more processing elements (PE), such as cores inside CPUs. Each PE can run one or more thread of serial instructions.

<p align="center">
  <img src="https://www.parallall.com/wp-content/uploads/2019/08/pfaces_hetro_model.png" />
</p>

pFaces has an acceleration engine that works accepts kernels representing the code to be accelerated. The kernel is developed by the user in C++ and OpenCL languages. pFaces comes with an SDK that users can use to develop the kernels independent of the pFaces accelerator. Once the kernel is developed, it can be passed to pFaces as a loadable object (a.k.a plugin) that is executed by pFaces on the HWC. The user can also control the behavior of his developed kernel via text configuration files without the need to modify the kernel object. The following figure shows the main components inside pFaces allowing loading the supplied kernel and running it in the HWC.

<p align="center">
  <img src="https://www.parallall.com/wp-content/uploads/2019/08/pfaces_structure.png" />
</p>

## Features of pFaces

  - A task-independent engine allowing for extensible usage and  automated acceleration of any compue-intensive algorithm.
  - Implemnts a hybrid MPI/OpenCL model targeting non-uniform clusters of heterogenous parallel compute devices, including: CPUs, GPUs and HW-accelerators.
  - Automated identification and utilization of node-level computation power and memory matching the case under acceleration.
  - Supports for automated online compilation of source kernels to match and utilize the features of underlying processing power of executing devices.
  - Customizable logging engine.
  - Native support for Linux, Windows and MacOS operating systems.

pFaces is intended to be a commertial acceleration ecosystem.
We provide here a demo version of pFaces with the following limited functionalities:
  - Running within a single compute-node. This means: you cannot use this demo version of pFaces within a cluster of multiple interconnected machines.
  - Running pFaces with one CPU, one GPU, or one HWA. Thios means: you cannot combine multiple devices to increase the number of processing elements. The targeted device can not have more than 20 compute units (e.g., 20 processor cores in an Intel CPU).
  - We provide only binaries that are compatibale Ubuntu 16.04, Ubuntu 18.04, Windows 10, and Mac Mojave.
  - Kernel auto-tuning is disabled.

Interessted users/developers can request exclusive non-redistributable EULA-covered access to a 
fully functional version after contacting [Mahmoud Khaled](http://www.mahmoud-khaled.com) personally.


# Kernels in pFaces
Kernels in pFaces are developed in an extensible version of OpenCL using some inline pFaces-related extensions and C++ interfaces. 
Any legacy OpenCL-kernel can be reimplemented to work with pFaces. 
Kernels in pFaces can be injected with some special markup languages that can be controlled by a kernel driver. 
A kernel driver is responsible for rendering the kernel to match the devices and the task under consideration and should be developed in C++. 
Kernel files migh contain several OpenCL-functions and the kernel driver coordinates the exections as desired. 
Afterwards, pFaces takes care of running the kernel using all targeted devices. 

## Acknowledgments

We gratefully acknowledge the support of Intel, Xilinx, NVIDIA, and Amazon corporations. Some of the used HW configurations to test pFaces were donated by NVIDIA Corporation. Many FPGA boards (e.g., DE10-Pro) were donated by Intel Corporation to test the tool on FPGA boards. A paid access to Amazon-AWS for testing the tool on an EC2-F1 instance was provided by Xilinx Corporation. Many tests on the HW configurations in Amazon-AWS Cloud were provided through a grant from Amazon.