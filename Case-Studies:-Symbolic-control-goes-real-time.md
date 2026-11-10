A well-known approach to synthesizing controllers enforcing complex specifications is based on so-called symbolic models (a.k.a. discrete abstractions). A given plant (a physical process described by a set of differential equations) is approximated by a symbolic model with finite state and input sets. Because the model is finite, algorithmic techniques from computer science are applicable to automatically synthesize discrete controllers enforcing complex logic specifications over the symbolic model. Finally, those discrete controllers (a.k.a. symbolic controllers) can be refined to hybrid controllers enforcing the same properties over the original continuous-time system.

The kernel [pFaces-SymbolicControl](https://github.com/mkhaled87/pFaces-SymbolicControl) runs on pFaces to automatically synthesize correct-by-construction embedded control software for dynamical systems using parallel symbolic control algorithms.

## Real-time Correct-by-construction Path Planning for a Self-driving Car

In the first video below, `pFaces-SymbolicControl` drives a car autonomously on a highway, keeping its lane while providing adaptive cruise control behavior. `pFaces-SymbolicControl` serves as an online synthesis engine connected to the Udacity self-driving vehicle simulator for visualization and closed-loop simulation.

[![Online Self driving Car - Adaptive Cruise Control](https://img.youtube.com/vi/QYiokP8zClc/0.jpg)](https://www.youtube.com/watch?v=QYiokP8zClc "Online Self driving Car - Adaptive Cruise Control")

In the second video, smart cruise control is enabled, allowing the vehicle to automatically change to a free lane when the current lane is blocked.

[![Online Self driving Car - Smart Cruise Control](https://img.youtube.com/vi/C00q9twUqmU/0.jpg)](https://www.youtube.com/watch?v=C00q9twUqmU "Online Self driving Car - Smart Cruise Control")

Glue code collects the vehicle state and sensor data and sends them to pFaces, which synthesizes a formally verified controller within one second while monitoring and synchronizing closed-loop execution with the simulator.

**Used Hardware**: Apple MacBook Pro (2018, 15", Intel Core i9 CPU / AMD Radeon Pro Vega 20 GPU).

## Cloud-connected Online Controller Synthesis Service

<p align="center">
  <img src="https://raw.githubusercontent.com/parallall/pFaces/master/images/pFaces_truck_platoon-768x291.png" alt="Cloud-connected online controller synthesis service for a truck fleet" />
</p>

In this case study, `pFaces-SymbolicControl` is deployed on Amazon AWS as a cloud-based controller synthesis service.

A fleet of trucks queries the online service for safe control strategies via a web API; the service synthesizes controllers tailored to each truck's situation and replies with a verified control strategy in real time.

**Used Hardware**: Amazon AWS cloud compute instances.

## Further Reading & Benchmarks

Additional case studies and complete benchmarks are presented in the following papers:

- Mahmoud Khaled and Majid Zamani. **[pFaces: An Acceleration Ecosystem for Symbolic Control](https://www.researchgate.net/publication/331135360_pFaces_An_Acceleration_Ecosystem_for_Symbolic_Control)**. HSCC 2019.
- Mahmoud Khaled, Eric S. Kim, Murat Arcak, and Majid Zamani. **[Synthesis of Symbolic Controllers: A Parallelized and Sparsity-Aware Approach](https://www.researchgate.net/publication/331135461_Synthesis_of_Symbolic_Controllers_A_Parallelized_and_Sparsity-Aware_Approach)**. TACAS 2019.
