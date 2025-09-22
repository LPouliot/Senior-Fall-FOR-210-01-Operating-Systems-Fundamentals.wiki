# Processes Creation

***

## Why to use procexp

It will show everything

If a system is compromised, task manager may not work

<img width="531" height="524" alt="image" src="https://github.com/user-attachments/assets/68a3fcd0-f79c-4090-9a82-96a268664a2a" />


## Create Process

1. The OS assigns the process a unique ID 

1. Memory space is allocated for this process to hold its components, including text, data, stack, and space for its Process Control Block (PCB).

1. The process PCB is initialized with values: 
* PID & PPID
* Register values are filled with zeroes, except the stack pointer and program counter. 
> 
> Stack pointer is filled → stack-allocated to it in step 2
> 
> Program counter → address of the program entry point

* Process state → New
* Process priority 

1. The OS  links this process to the scheduling queue
* Process state is changed to Ready

1. The OS creates other data structures to keep track of processes activity.


## Process Creation - Linux

start init or Kernel PANIC!

<img width="962" height="472" alt="image" src="https://github.com/user-attachments/assets/bd004bc6-348f-4cc0-bd23-a6aa989f492b" />

<img width="769" height="425" alt="image" src="https://github.com/user-attachments/assets/0f24e29e-0a30-4733-a434-2e8a2e62906f" />


## Creating a new process using the system call fork()

Fork() is a system call 

Start execution from the point where fork() was called. 

**Not the beginning of the program.**

Processes can fork to start other processes

<img width="603" height="208" alt="image" src="https://github.com/user-attachments/assets/24302f13-162e-427d-8782-a8986650ba3f" />



## fork() 

_Need to call exec() to run different code from the main parent process_ 

<img width="875" height="282" alt="image" src="https://github.com/user-attachments/assets/e879cb0f-6290-4781-bbc9-525e05e07f20" />

Creating a process, kernel & user mode

https://levelup.gitconnected.com/operating-system-process-management-26c73901166

<img width="714" height="566" alt="image" src="https://github.com/user-attachments/assets/2545c70c-1d82-4d41-93cb-b3ac15d5def6" />


<img width="694" height="653" alt="image" src="https://github.com/user-attachments/assets/480f5731-26fc-448e-b351-d3c97cf73119" />


Child process return 0, parent always return a value >0 (PID of its child)


<img width="825" height="574" alt="image" src="https://github.com/user-attachments/assets/f240d6c4-5d16-4709-ab27-5dcda2326bb9" />


## exec()

Does not make sense that the process can only copy itself!

<img width="698" height="519" alt="image" src="https://github.com/user-attachments/assets/a4f40da0-643c-424d-8972-9762a9882104" />


## Process Creation in Windows

A process created from user mode is always created with one thread within it.

Used System Calls:
* CreateProcess
* CreateProcessAsUser


## Create Process

In Windows, processes run under the context of users. User could be:

* Administrator
* DefaultAccount
* Guest
* SYSTEM
* NETWORK SERVICE
* LOCAL SERVICE

To verify the local user accounts on a system, run `Get-LocalUser` from a PowerShell prompt.


## Process Termination

A process terminates when it finishes executing its final statement and asks the operating system to delete it by using the exit() system call.

All the resources of the process—including physical and virtual memory, open files, and I/O buffers—are deallocated by the operating system.


## `Further Reading` - Processes/DLLs to know

The ntdll.dll file is a file created by Microsoft with a description of "NT Layer DLL" and is the file containing NT kernel functions. That is why it is accessed by more than one process at a time























