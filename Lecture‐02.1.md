# Processes

***

## Processes

A `program` is a static sequence of instructions, whereas a `process` is a container for a set of resources used when executing the instance of the program.

A process never consumes a CPU. Its the thread inside the process which consumes the system resources like CPU, Memory etc. 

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

Task manager in the book: https://learning.oreilly.com/library/view/windows-internals-seventh/9780133986471/ch01.html#ch01lev2sec5


## Processes Handles

These map to various system resources such as files, semaphores, and synchronization objects that are accessible to all threads in the process.

It has handles to external resources, such as files, needed during the execution of its task. 

<img width="569" height="422" alt="image" src="https://github.com/user-attachments/assets/16be266e-1153-4837-b229-d9b78d990435" />


## Processes

stack: function parameters, return addresses, and local variables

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

Each process may be in one of the following states:
* • New. The process is being created.
* • Running. Instructions are being executed.
* • Waiting. The process is waiting for some event to occur (such as an I/O completion or reception of a signal).
* • Ready. The process is waiting to be assigned to a processor.
* • Terminated. The process has finished execution.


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
* Any process or application run by the user

System Processes (aka: Kernel Processes)
* In kernel mode, not run by the user
* Logon processes and the session manager 

Service Processes
* Task scheduler and print spooler services 
* type "servies" in the computer bar to see all

Environment subsystem server processes
* Windows Subsystem for Linux (WSL)
* Win32 Subsystem (User Mode)


## Kernel-mode Components

Familiarize with these: 

<img width="923" height="405" alt="image" src="https://github.com/user-attachments/assets/3a7dd11f-4d7c-4e5a-9d48-47afadd2629f" />

ntoskrnl.exe is the core Windows NT kernel executable that provides essential system services including memory management, process/thread scheduling, I/O operations, security, and hardware abstraction. In digital forensics, analyzing ntoskrnl.exe helps detect rootkits, identify Windows versions, and understand system integrity.

`hal.dll (Hardware Abstraction Layer):`
* It is a Windows kernel-mode component that provides a standardized interface between the operating system and computer hardware. It abstracts hardware-specific details like interrupt controllers, timers, and system buses, allowing the same Windows kernel to run on different hardware platforms without modification. In digital forensics, hal.dll analysis helps identify hardware configuration, detect hardware-level malware, and verify system integrity.

`win32k.sys:`
* It is a Windows kernel-mode system driver that implements the Windows subsystem's graphical user interface (GUI) and windowing functions. In digital forensics, win32k.sys is significant for analyzing GUI-based malware, understanding user interaction artifacts, and investigating graphics-related system compromises.

`hvix64.exe:` 
* is a Windows Hyper-V related executable that supports virtualization infrastructure on 64-bit Windows systems. In digital forensics, hvix64.exe analysis is important for investigating virtualization-based security bypasses, VM escape attempts, hypervisor-level malware, and understanding the virtual environment configuration of compromised systems.

`ntdll.dll:`
* is a fundamental Windows system library that provides the lowest-level user-mode interface to the Windows NT kernel. It contains native Windows NT APIs and system call wrappers that translate user-mode requests into kernel-mode system calls, serving as the bridge between user applications and ntoskrnl.exe. In digital forensics, ntdll.dll analysis is crucial for detecting API hooking, process injection attacks, and understanding how malware interacts with core Windows functionality.

`kernel32.dll:`
* is a core Windows system library that provides essential Win32 API functions for user-mode applications. It handles fundamental operations like process/thread management, file I/O, memory allocation, library loading, and system information retrieval, acting as a higher-level interface above ntdll.dll. In digital forensics, kernel32.dll analysis is vital for understanding malware behavior, detecting API hooking attacks, identifying process manipulation techniques, and analyzing how applications interact with core system functions.RetryClaude can make mistakes. Please double-check responses.



## Ideas to think about - Processes 

Since an attacker's code must exist within a process to execute on the system, many administrators, when faced with the question of whether a system is compromised, will immediately fire up a console and use commands like ps or tasklist to call up a list of the currently running processes on the system.



## Processes

Analysis of the system for an unusual process involves much more than merely listing the names of the processes that are currently running. 

Each process should be examined in detail to determine whether it has a legitimate purpose.



























