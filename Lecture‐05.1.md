# System Calls & APIs

## System Call

Function used by user program to request a service from the operating system

System calls are the only entry points into the kernel system. 

All programs needing resources must use system calls.

<img width="594" height="402" alt="image" src="https://github.com/user-attachments/assets/cad35413-fea6-4458-8bbf-afe6d66d6b76" />


Example of copying file contents into another file

<img width="734" height="510" alt="image" src="https://github.com/user-attachments/assets/89bf22b7-7b87-4193-824d-931955fb7ef4" />

From class whiteboard:

<img width="456" height="277" alt="image" src="https://github.com/user-attachments/assets/9312735a-b4ef-4149-a3f5-961e5ecb69a1" />

## Categories of System Calls

There are different categories of system calls:

1. Process control: _create, terminate, allocate and free memory._
1. File management: _create, open, close, delete, and read file._
1. Device management
1. Information maintenance
1. Communication

## Examples of System Calls

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-8bdaf3ca-7fff-3912-1e4c-c6a851cfe15a">
  | Windows | Linux
-- | -- | --
Process Control | CreateProcess()ExitProcess()WaitForSingleObject() | fork()exit()wait()
File Manipulation | CreateFile()ReadFile()WriteFile()CloseHandle() | open()read()write()close()
Device Manipulation | ReadConsole()WriteConsole() | read()write()

</b><!--EndFragment-->

<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-0ca6de4b-7fff-67ca-bf48-5cfb840223b6">
  | Windows | Linux
-- | -- | --
Information Maintenance | GetCurrentProcessID()SetTimer()Sleep() | getpid()alarm()sleep()
Communication | CreatePipe()CreateFileMapping()MapViewOfFile() | pipe()shmget()mmap()
Protection | SetFileSecurity()InitlializeSecurityDescriptor()SetSecurityDescriptorGroup() | chmod()umask()chown()

</b><!--EndFragment-->


## System Calls

System call offers the services of the operating system to the user programs via **API (Application Programming Interface)**.

So why use APIs in user processes rather than system calls directly?

<img width="808" height="384" alt="image" src="https://github.com/user-attachments/assets/15e67a54-570f-4326-a474-87c11f910167" />


## Windows API - CreateFileA

An example of an API

* Creates or opens a file or I/O device.
* The function returns a handle that can be used to access the file or device
* Different APIs to Create a File: CraeteFile, CreateFileA, and CreateFileW

https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea

<img width="880" height="354" alt="image" src="https://github.com/user-attachments/assets/2ceec067-13b0-4f00-b257-d9c9aed68c20" />


## Linux API

The Linux API is the kernel–user space API, which allows programs in user space to access system resources and services of the Linux kernel.

Examples: open(), write(), close(), and alloc_memory()

https://man7.org/tlpi/


## Windows & Linux APIs

An application programming interface (API) is a way for two or more computer programs to communicate with each other. 

It is a type of software interface, offering a service to other pieces of software.


## API vs System Call

System call
 
* Method which allows a program to request services from the operating system’s kernel.

API 

* Set of protocols, routines, and functions which allows the exchange data among various applications and devices.	

* Define the methods of communication among various components, such as web-based system, operating system, database or software library.


https://developers.google.com/maps/documentation/javascript/overview


## Further Reading - Windows API - Examples

Examples on Windows APIs used by malware: 
* https://malapi.io/
















