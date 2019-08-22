More about symbolic control.

The kernel [pFaces-SymbolicControl](https://github.com/mkhaled87/pFaces-SymbolicControl) runs on pFaces to synthesize, automatically, correct-by-construction embedded control software for dynamical systems. They implemented novel parallel algorithms to accelerate one common technique of symbolic control. 

## Real-time Correct-by-construction Path Planning for a Self-driving Car

In the the next video, we present a demo where the tool pFaces/GB_FP is used to drive, autonomously, a car in the high way. In the first video, the car should keep the lane and provide and adaptive cruise control behaviour. pFaces/GB_FP is used here as an online synthesis engine. A simulator (namely Udacity self-driving vehicle simulator) is used to simulate and visualize the vehicle.

[![Online Self driving Car - Adaptive Cruise Control](http://img.youtube.com/vi/QYiokP8zClc/167.jpg)](https://www.youtube.com/watch?v=QYiokP8zClc "Online Self driving Car - Adaptive Cruise Control")

In this second video, we switch on the smart cruise control feature. This allows the vehicle to automatically move to a free lane if the current lane is blocked.

[![Online Self driving Car - Smart Cruise Control](http://img.youtube.com/vi/C00q9twUqmU/0.jpg)](https://www.youtube.com/watch?v=C00q9twUqmU "Online Self driving Car - Smart Cruise Control")

A glue code is developed to collect the car state and sensor data and send them to pFaces. pFaces then synthesizes a formally-verified controller that works within one second. The glue code keeps monitoring the real-time behavior snd synchronizing between pFaces and the simulator.

**Used HW**: Apple MacBook pro 2018 15" (Intel Core i9 CPU / AMD Vega 20 GPU).


## Cloud-connected Online Controller Synthesis Service

![alt text](https://parallall.com/Data/Sites/1/media/images/cloud_truck.png)


In this case study, we deployed pFaces-SymbolicControl on the Amazon AWS as controller synthesis service.

Here we are showing a fleet of trucks that keep asking the online service for best control strategies. The service synthesizes controllers based on the truck situation and replies with a strategy in real-time.

**Used HW**: instances from Amazon AWS Cloud-computing


## More applications of pFaces-SymbolicControl

More case studies and complete benchmarks can be found in the following papers of the tool:

- Mahmoud Khaled and Majid Zamani. **[pFaces: An Acceleration Ecosystem for Symbolic Control](https://www.researchgate.net/publication/331135360_pFaces_An_Acceleration_Ecosystem_for_Symbolic_Control)**. HSCC 2019
- Mahmoud Khaled, Eric S Kim, Murat Arcak, and Majid Zamani. **[Synthesis of Symbolic Controllers: A Parallelized and Sparsity-Aware Approach](https://www.researchgate.net/publication/331135461_Synthesis_of_Symbolic_Controllers_A_Parallelized_and_Sparsity-Aware_Approach)**. TACAS 2019.
