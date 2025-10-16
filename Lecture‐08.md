# Shared Memory & DLL

## Dynamic Link Libraries DLLs

Instead of having every application write their own File/Open or File/Save dialogs, all applications can simply use the common dialog code provided by Windows in the comdlg32.dll file

saved usually in system32 -> 64 bit version of dll 

Why dynamic?

<img width="312" height="160" alt="image" src="https://github.com/user-attachments/assets/b21e5714-8568-4a11-a4d5-04e08100c28d" />

## Dynamic Link Libraries DLLs

Kernel32.dll is shared between two processes.

<img width="411" height="183" alt="image" src="https://github.com/user-attachments/assets/77585e85-860b-4196-b3ef-6e7d38c64c53" />


## PAGE_WRITECOPY

Before 

<img width="407" height="213" alt="image" src="https://github.com/user-attachments/assets/18eac2e3-ea46-4e3f-812b-b34c7b97f500" />

After

<img width="411" height="216" alt="image" src="https://github.com/user-attachments/assets/9636ad1f-bab6-4365-abff-8bee0152ef2d" />

## Mapped Files

Map a virtual memory space directly to normal files. This has several advantages including:

* No need for direct file I/O (reads and writes).

* The data structures created in memory will be saved in the file for later use by the same or other programs. 

* Convenient and efficient in-memory algorithms (sorts, search trees, string processing, and so on)

* Multiple processes can share memory by mapping their virtual address spaces to the same file

A more general technique for sharing memory between processes is using Memory Mapped Files

When an image file (EXE or DLL) is loaded, it’s mapped to memory using memory-mapped files

**A memory-mapped file contains the contents of a file in virtual memory. **

This mapping between a file and memory space enables an application, **including multiple processes, to modify the file by reading and writing directly to the memory**

Windows memory-mapped file functionality can also map virtual memory space directly to normal files. This has several advantages.

* There is no need to perform direct file I/O (reads and writes).

* The data structures created in memory will be saved in the file for later use by
* the same or other programs. Be careful about pointer usage

* Convenient and efficient in-memory algorithms (sorts, search trees, string, processing, and so on) can process file data even though the file may be much larger than available physical memory

* Multiple processes can share memory by mapping their virtual address spaces to the same file

The OS itself uses memory mapping to implement DLLs and to load and

This means executables and DLLs are their own backup. In fact, Windows creates a Memory
Mapped File for executables and DLLs (which also explains why such files cannot be deleted
since there is at least one open handle to the files).

Memory mapping can significantly speed up file processing, and it provides a mechanism for memory sharing between processes.

Dynamic link libraries (DLLs) are an essential special case of file mapping and shared memory in which files (primarily read-only code files) are mapped into the process address space for execution.





















