# Threads

***

## Threads

Single-threaded process 
* more consuming 

Multihead-threaded process 
* Takes up less time/resources

<img width="640" height="400" alt="image" src="https://github.com/user-attachments/assets/dc1955e2-fda7-4d1b-b240-af9c11a289f0" />


A thread includes the following essential components:
* The contents of a set of CPU registers representing the state of the processor
* Two stacks—one for the thread to use while executing in kernel mode and one for executing in user mode
* A private storage area called thread-local storage (TLS) 
* A unique identifier called a thread ID 

The benefits of `multithreaded programming`:
* Responsiveness
* * A process can continue running even if part of it is blocked. Ex: web browser

* Resource sharing
* * threads share the memory and the resources of the process to which they belong

* Economy
* * Since threads share resources, it is less costly to create multiple threads

* Scalability
* *Threads may be running in parallel on different processors.


<img width="829" height="277" alt="image" src="https://github.com/user-attachments/assets/9ac99cbf-b2aa-4e18-b5b3-444dd2d9da4f" />


## Thread vs Process

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0ba6874f-7fff-08e1-2446-4da331d41b47">
Process | Thread
-- | --
A program is in execution | A task/segment of a process is in execution
Not Lightweight | Lightweight
Needs more time to create and terminate. Each requires a new system call | Needs less time to create and terminate. Single system call can create more than one thread
Different processes do not share data, A process has its stack, heap memory, and data map. | Different threads of the same process, share the same data. Threads shares instruction, global, and heap regions. However, it has its register and stack.


continuation.. 


<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-153c4a11-7fff-335e-c3d1-717b7f1ee95f">
Process | Thread
-- | --
takes more time for context switching. | It takes less time for context switching.
consumes more resources | consume fewer resources.
The process is mostly isolated. | Threads share memory.
use the IPC mechanism for communication, which increases the number of system calls. | Consumes very few, or no system calls because of communication between threads that can be achieved using shared memory

</b><!--EndFragment-->


## Multithreading Models

One-to-One Model:

<img width="743" height="323" alt="image" src="https://github.com/user-attachments/assets/02a61154-3a35-4ae0-b61b-9c8253f7635d" />


Many-to-One Model:

<img width="458" height="452" alt="image" src="https://github.com/user-attachments/assets/a0f897b6-cbd0-447f-a45a-0a40e297d69b" />


Many-to-Many Model:

<img width="492" height="419" alt="image" src="https://github.com/user-attachments/assets/eb573165-18a7-4f44-90d5-c4877345b8f5" />


Two-level model:

<img width="593" height="423" alt="image" src="https://github.com/user-attachments/assets/0f330597-5ba4-41cc-90b9-613e13b39cd0" />


## Multicore Programming

<img width="850" height="454" alt="image" src="https://github.com/user-attachments/assets/98203abf-c350-4fb0-b43f-a71bd4a6de87" />


## Thread Libraries

A thread library provides the programmer with an API for creating and managing threads.

Three main thread libraries are in use today: 
* (1) POSIX Pthreads 
* (2) Win32
* (3) Java


## Thread Scheduling

Kernel-level threads are scheduled by the operating system. 

User-level threads are managed by a thread library, and the kernel is unaware of them.


## Thread Pools

The general idea behind a thread pool is to create a number of threads at process startup and place them into a pool, where they sit and wait for work. 

<img width="670" height="255" alt="image" src="https://github.com/user-attachments/assets/d8a8bae3-599d-4577-b85d-b937ff680498" />



























