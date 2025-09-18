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

System Call:
* Used to create and terminate the region 

<img width="778" height="525" alt="image" src="https://github.com/user-attachments/assets/a40f2aeb-536e-452d-a276-60b3f26a7f80" />


## Communication in Client-Server Systems


### `Sockets:` Network communication endpoints that enable processes to communicate across networks or locally Characteristics.

Scope: 
* Both local (same machine) and remote (different machines)

Types: 
* TCP sockets (reliable), UDP sockets (fast), Unix domain sockets (local only)

Bidirectional: 
* Full duplex communication

Use Cases:
* Web servers communicating with browsers
* Database client-server connections
* Distributed applications

Example: 
* A web browser connecting to a web server using TCP sockets

### `Remote Procedure Calls (RPC):`  High-level abstraction that makes remote function calls appear like local function calls Characteristics.

Scope: 
* Primarily remote (different machines), but can be local

Abstraction: 
* Hides network complexity from programmers

Synchronous: 
* Calling process typically waits for response

Protocol: 
* Uses underlying transport (often TCP/UDP)

Use Cases:
* Distributed computing systems
* Client-server applications where remote functions are called

Example: 
* A client application calling a function on a remote server as if it were a local function

### `Pipes:` Communication channels that connect output of one process to input of another. Types & Characteristics.

Anonymous Pipes:
* Scope: Local only (same machine)
* Relationship: Parent-child processes
* Direction: Unidirectional
* Persistence: Temporary (exist only while processes run)

Named Pipes (FIFOs):
* Scope: Local processes (can be unrelated)
* Direction: Can be bidirectional
* Persistence: Exist in filesystem
* Access: Multiple processes can access

Use Cases:
* Shell command chaining (ls | grep pattern)
* Parent-child process communication
* Inter-process data streaming

<img width="418" height="300" alt="image" src="https://github.com/user-attachments/assets/8333cc58-16d6-4dcd-bac2-a77cf224a8e5" />


## Process Synchronization

<img width="731" height="368" alt="image" src="https://github.com/user-attachments/assets/75d97d4d-da49-4a41-9456-ca6efb4014fa" />

<img width="702" height="349" alt="image" src="https://github.com/user-attachments/assets/947ae4e8-f9c7-4003-bef8-67c2f2222d00" />

ensures that processes can only have one task and save it in memory (ex: a file) from the disk at a time before moving it to the next process. 

<img width="759" height="417" alt="image" src="https://github.com/user-attachments/assets/b5a081f0-e45e-43a4-984a-90c64ef0561d" />

<img width="806" height="200" alt="image" src="https://github.com/user-attachments/assets/d19c4f64-879e-4564-84a2-d125a4946875" />

Check the counter for the correct items in the queue 


## The Critical-Section Problem

common variables, updating a table, writing a file,

Counter = would be in the critical section 
* helps with Synchronization so processes don't access the files at the same time to cause data errors 

<img width="429" height="387" alt="image" src="https://github.com/user-attachments/assets/e613d43c-d551-4fe1-a360-035cae51ce6b" />

## Binary Semaphore

like a flag given to the process, saying it is either using something or not 

AKA: Signal System 

Binary = 0 or 1 

<img width="390" height="357" alt="image" src="https://github.com/user-attachments/assets/cb03966c-e0fe-4778-9113-fa4ecb3bf201" />


## Counting 

Has more sections that may or may not be available 

Ex: two are used up, but one, so that one can be used 

<img width="537" height="356" alt="image" src="https://github.com/user-attachments/assets/ef93c5e0-8c46-4e06-8120-c67969a192aa" />


## semaphore vs mutex


### `Mutex (Mutual Exclusion)`

Definition: 
* A locking mechanism that ensures only one thread can access a critical section at a time

Key Characteristics:
* Binary: Only two states - locked (1) or unlocked (0)
* Ownership: Only the thread that locks it can unlock it
* Purpose: Protects shared resources from concurrent access
* Blocking: Thread blocks if mutex is already locked

### `Semaphore`

Definition: 
* A signaling mechanism that controls access to a resource pool or coordinates between threads

Key Characteristics:
* Counter-based: Has an integer value (can be 0, 1, 2, 3, etc.)
* No ownership: Any thread can signal (increment) or wait (decrement)
* Purpose: Controls access to multiple resources or synchronizes execution
* Blocking: Thread blocks when counter reaches 0

Types:

* Binary Semaphore:
>
> Counter: 0 or 1
>
> Similar to mutex but without ownership

* Counting Semaphore:
>
> Counter: 0 to N
>
> Manages multiple identical resources


https://www.youtube.com/watch?v=8wcuLCvMmF8

https://barrgroup.com/embedded-systems/how-to/rtos-mutex-semaphore


<img width="513" height="491" alt="image" src="https://github.com/user-attachments/assets/e1af9a2b-d4f6-4156-a800-0cac8ac7e8fb" />

Mutex (Mutual Exclusion):
* Purpose: Ensures that only one thread or process accesses a shared resource at a time.
* Ownership: A mutex is owned by the thread that locks it. Only the thread that locks it can unlock it.
* Binary: A mutex is essentially a binary lock (either locked or unlocked).
* Use Case: It's ideal for situations where only one thread should access a resource, e.g., updating shared variables.
* Example: If Thread A locks the mutex, other threads trying to access the resource will have to wait until Thread A unlocks it

Semaphore:
* Purpose: Controls access to a resource pool that has a limited number of instances. Semaphores allow multiple threads to access a shared resource, up to a defined limit.
* No Ownership: Any thread can signal (increment) or wait (decrement) the semaphore. There is no ownership concept.
* Counter-based: A semaphore maintains a counter to track how many resources are available.
* * Binary Semaphore: Acts like a mutex (value is 0 or 1).
* * Counting Semaphore: Can have any non-negative value and allows a defined number of threads to access the resource simultaneously.
* Use Case: Ideal for managing access to resources where more than one thread can access the resource simultaneously, but there’s a fixed limit (e.g., a connection pool).
* Example: If the semaphore counter is set to 3, it will allow up to three threads to access the resource. When a thread finishes, it releases (signals) the semaphore, incrementing the counter.

<img width="614" height="181" alt="image" src="https://github.com/user-attachments/assets/f1117982-e657-47af-b844-20ab3dd8d246" />

<img width="754" height="82" alt="image" src="https://github.com/user-attachments/assets/64e830ad-6304-4b37-b4a5-5b48b75a936e" />


## Deadlocks

A deadlock situation can arise if the following four conditions hold simultaneously in a system:

1. **Mutual exclusion.** 

2. **Hold and wait.** 

3. **No preemption.**

4. **Circular wait.** 


<img width="515" height="395" alt="image" src="https://github.com/user-attachments/assets/2487945e-5112-4ccf-a661-4705f9dfcd66" />


## Resource-Allocation Graph

<img width="402" height="455" alt="image" src="https://github.com/user-attachments/assets/e821a4df-f250-43b5-9216-0b5d95cfcabe" />


<img width="571" height="462" alt="image" src="https://github.com/user-attachments/assets/a283e0a1-ec55-41aa-8b22-63d71776a542" />


<img width="689" height="464" alt="image" src="https://github.com/user-attachments/assets/8bf23ec3-4ce9-442b-a874-cea51ef3dd01" />


## Deadlocks

Take a look at the examples and see if they are deadlocked or not

Deadlock?

<img width="693" height="454" alt="image" src="https://github.com/user-attachments/assets/c22b07b6-09fb-46e2-b751-808fae063f87" />

No deadlocks:

<img width="493" height="323" alt="image" src="https://github.com/user-attachments/assets/d7d2ed64-4435-44af-8dd2-2d486d32d391" />

No deadlocks:

<img width="481" height="334" alt="image" src="https://github.com/user-attachments/assets/4823512b-c5d3-4c27-8f22-c4cdd80a2000" />

Deadlock:

<img width="472" height="320" alt="image" src="https://github.com/user-attachments/assets/0922ed34-e7ef-456b-9fb4-93909a48bc52" />

No Deadlock:

<img width="445" height="280" alt="image" src="https://github.com/user-attachments/assets/4804e61b-2d36-4e95-9dcd-b2da3a1643fc" />

No Deadlock:

<img width="482" height="336" alt="image" src="https://github.com/user-attachments/assets/4d212ad5-b943-483a-ab8a-4e3b463637db" />

Deadlock:

<img width="309" height="398" alt="image" src="https://github.com/user-attachments/assets/e6eaecf9-7282-4042-a6d9-8fb629f0733a" />


## Methods for Handling Deadlocks

Generally speaking, we can deal with the deadlock problem in one of three ways:

* We can use a protocol to `prevent` or avoid deadlocks, ensuring that the system will never enter a deadlocked state.

* We can allow the system to enter a deadlocked state, `detect` it, and `recover`.

* We can `ignore` the problem altogether and pretend that deadlocks never occur in the system.









































