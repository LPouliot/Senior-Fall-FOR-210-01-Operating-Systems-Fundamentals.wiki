# IPC & Synchronization 

*** 

## Overview

IPC
* Message Sharing vs Shared Memory
* Sockets, Pipes, & RPC


Process Synchronization
* Semaphore vs Mutex


Deadlocks


## Interprocess Communication

Shared-Memory Model: 
* processes communicate by establishing a common memory region that all participating processes can access. Information exchange occurs through direct reading and writing operations to this shared memory space.

Message-Passing Model: 
* Processes communicate by sending and receiving messages between each other, rather than accessing shared memory locations.

Key Differences:
* Message Passing Advantages:
>
> Better suited for transferring small amounts of data since it eliminates synchronization conflicts
>
> Simpler to implement in distributed systems where processes run on different computers

* Shared Memory Advantages:
>
> Provides optimal speed and communication efficiency
>
> Operates faster than message passing because it avoids frequent system calls

Performance Comparison: 
* Message-passing systems require system call overhead for each communication operation, involving time-consuming kernel intervention. Shared-memory systems only need system calls during initial setup to create the shared region. After establishment, memory access operations function like regular memory reads and writes without requiring kernel assistance, resulting in superior performance.

<img width="778" height="525" alt="image" src="https://github.com/user-attachments/assets/a40f2aeb-536e-452d-a276-60b3f26a7f80" />


























