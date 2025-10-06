# Virtual Memory 

Virtual memory is a memory management technique that provides processes with an abstraction of memory separate from physical RAM. Each process believes * it has access to a large, continuous address space, when in reality:
* Physical memory (RAM) is shared among all processes
* The OS and hardware work together to map virtual addresses to physical addresses
* Pages can be stored on disk when RAM is full


The system commit limit is the total of RAM plus paging file(s), representing the maximum memory that can be allocated across all processes.

Virtual memory is an abstraction that gives each process the illusion of having its own private, contiguous address space. In reality, the physical RAM is shared among all running processes, and the OS manages the mapping between virtual addresses (what programs see) and physical addresses (actual RAM locations).

Why Do We Need It?

Without virtual memory, we'd face several problems:
* Programs would need to know exactly where in physical memory they'll run
* Only a few programs could run simultaneously
* Programs could easily crash each other by writing to wrong memory locations
* Memory fragmentation would waste significant space


## Virtual Memory & Pages 

Modern systems have three layers:
>
> User-mode virtual address space - separate for each process
>
> Kernel-mode virtual address space - shared system-wide
>
> Physical memory + Paging files - the actual hardware resources

<img width="654" height="366" alt="image" src="https://github.com/user-attachments/assets/9b65cf0c-8320-4bcd-a78b-2e600511d683" />


## Shared kernel-mode Memory 

<img width="557" height="487" alt="image" src="https://github.com/user-attachments/assets/ff17b896-238f-4b94-97a3-76ad5e22ca16" />


## 32-bit (× 86) virtual address space

<img width="823" height="267" alt="image" src="https://github.com/user-attachments/assets/dd0bf401-f4ce-423a-a5e1-3729ce3a0021" />

## 64-bit (× 64) virtual address space

Advanced Micro Devices created the × 64 processor architecture, which allows memory access of up to 256 TB of virtual address space.

most modern processors support only 48 bits of virtual and physical addresses

<img width="864" height="204" alt="image" src="https://github.com/user-attachments/assets/e5a2d9c3-80a8-4931-9604-b11e107e65fb" />


## Process Address Space


Each process gets its own virtual address space, typically ranging from 0 to some maximum value (like 2^32 or 2^64). From the program's perspective, it has this entire space to itself.
The actual physical address space is your RAM—perhaps 8GB, 16GB, or more. The OS maps portions of virtual addresses to physical addresses dynamically.


Pages and Frames

Memory is divided into fixed-size blocks:
* Pages: blocks of virtual memory (typically 4KB)
* Frames: blocks of physical memory (same size as pages)

When a program accesses a virtual address, the OS translates it to find which physical frame contains that data.

<img width="735" height="479" alt="image" src="https://github.com/user-attachments/assets/aea29654-b7a7-4ae1-8ae0-3a0ad655065a" />


## Virtual Memory allocation

<img width="921" height="210" alt="image" src="https://github.com/user-attachments/assets/ce8a57b4-50e2-4a79-851e-33453c29edc7" />


## Memory Types - Explore using VMMap

* Image
* Mapped File
* Shareable
* Heap
* Stack
* Private Data
* Page
* Unusable
* Free

Protection - for the executable code of an execution, there is read and execution, not write, in case a program tries to change it

## Page State

<img width="984" height="242" alt="image" src="https://github.com/user-attachments/assets/571e5583-2011-47bc-874f-3bd342a5f6d2" />


## Page Protection

<img width="810" height="377" alt="image" src="https://github.com/user-attachments/assets/32ee11fb-42e0-47e7-9f7c-753f56b5e74b" />


## Page Protection

<img width="945" height="354" alt="image" src="https://github.com/user-attachments/assets/3b91381b-3546-4f36-a0f6-a6fadb5be84c" />


## VirtualAlloc 

VirtualAlloc function

https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc?redirectedfrom=MSDN

<img width="435" height="424" alt="image" src="https://github.com/user-attachments/assets/7cbb500d-80a0-47bb-a469-3f3e53ee6a00" />





