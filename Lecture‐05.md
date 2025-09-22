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
























