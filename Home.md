### Introduction
The NVIDIA® Messaging Accelerator (VMA) library accelerates latency-sensitive and throughput-demanding TCP and UDP socket-based applications by offloading traffic from the user-space directly to the network interface card (NIC) or Host Channel Adapter (HCA), without going through the kernel and the standard IP stack (kernel-bypass).

VMA leverages the following benefits:
Implements the legacy POSIX socket interface

* Increases:
  * Throughput
  * Packets per Second (PPS)
  * Requests per Second (RPS)

* Reduces:
  * Network latency
  * The magnitude of network latency spikes
  * Context switches and interrupts

* Network congestion
  * Data copying and moving in unicast and multicast applications
  * Improves CPU utilization
  * Compatible with Ethernet
 
The [VMA architecture](Architecture) page includes additional information.

### Additional Information
Main VMA page on Nvidia.com: [click here](https://docs.nvidia.com/networking/software/accelerator-software/index.html#vma)
  
### Technical Support
Have a question? please open a [github issue](https://github.com/Mellanox/libvma/issues) or contact support@nvidia.com.  
You can also ask in our VMA [discussion list](http://groups.google.com/group/libvma-dev).  
