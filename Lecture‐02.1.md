# Processes

***

## Processes

A `program` is a static sequence of instructions, whereas a `process` is a container for a set of resources used when executing the instance of the program.

Ex:
Calc ():
* x = 5
* y = 3
* z = x + y
* print (z)

The process and its 
resources:
* Like a container for multiple resources 

VAS:
* Vulnerability Assessment Services 

<img width="593" height="369" alt="image" src="https://github.com/user-attachments/assets/a202a28b-2ccb-4919-a225-727aa46f74e8" />

Example:
* Notepad.exe
* * Program -> code 

* Execute Notepad.exe 
* * process 
* * * instructions 

Processes are executed by threads:
* Threads are sections of the process, which are executed separately depending on what is needed
* Threads have their own token

## Processes Components

Private Virtual Address Space
* Memory space within the partitions of the RAM

An executable program

List of open handles

Security context

Process ID
* tool: Sysinternals Suite

Like a fancier version of Task Manager
* procexp

<img width="990" height="822" alt="image" src="https://github.com/user-attachments/assets/9cc3c7da-32a3-404b-87f9-3ab912ed0a22" />


At least one thread of execution


## Processes Handles

These map to various system resources such as files, semaphores, and synchronization objects that are accessible to all threads in the process.

It has handles to external resources, such as files, needed during the execution of its task. 

<img width="569" height="422" alt="image" src="https://github.com/user-attachments/assets/16be266e-1153-4837-b229-d9b78d990435" />


## Processes

It also includes the current activity, as represented by the value of the program counter and the contents of the processor’s registers

text:
* Read and execute permissions

Data:
* Global variables 

Heap: 
* Can take data from it (I think)

Stack:
* Local Variables
* function parameters
* retain address 
* Has read and write permissions 
* Is a target for malware


<img width="326" height="505" alt="image" src="https://github.com/user-attachments/assets/95150c2f-b226-4992-af80-142106a2a3eb" />

Instruction Pointer / Program Counter
* Basically keeps track of what is currently being executed

## Process State

It is important to realize that only one process can be running on any processor at any moment. Many processes may be ready and waiting.

<img width="933" height="422" alt="image" src="https://github.com/user-attachments/assets/c9738646-ce3f-405d-92d7-a032d3eff754" />



## Queues

<img width="763" height="418" alt="image" src="https://github.com/user-attachments/assets/f9a0099b-38bc-4e2e-b8bc-ad7b699ad574" />



## Process Control Block

<img width="523" height="509" alt="image" src="https://github.com/user-attachments/assets/7ce22d0f-3378-4aba-b7d1-b67ff0540ded" />

Important for the processor to understand the state of each control block

PCB is stored in the Kernel, making it harder to read
* has info about processes running on the system.

## Process Environment Block

<img width="713" height="515" alt="image" src="https://github.com/user-attachments/assets/5aae5b88-9f81-48db-a240-dfb2dee7dc5d" />


## Types of Processes

User Processes


System Processes (aka: Kernel Processes)


Service Processes


Environment subsystem server processes
* Windows Subsystem for Linux (WSL)
* Win32 Subsystem (User Mode)


## Kernel-mode Components

<img width="923" height="405" alt="image" src="https://github.com/user-attachments/assets/3a7dd11f-4d7c-4e5a-9d48-47afadd2629f" />



## Ideas to think about - Processes 

Since an attacker's code must exist within a process to execute on the system, many administrators, when faced with the question of whether a system is compromised, will immediately fire up a console and use commands like ps or tasklist to call up a list of the currently running processes on the system.



## Processes

Analysis of the system for an unusual process involves much more than merely listing the names of the processes that are currently running. 

Each process should be examined in detail to determine whether it has a legitimate purpose.



























