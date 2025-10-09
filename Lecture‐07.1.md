# Memory Allocation

## Address Translation

When a program accesses memory address 0x12345678, here's what happens:

The CPU's Memory Management Unit (MMU) splits this into:

## Page number: 
which virtual page (upper bits)

## Offset: 
location within that page (lower bits)

The MMU looks up the page number in the page table
If the valid bit is set (page is in RAM):

Combine the physical frame number with the offset
Access that physical memory location
Continue execution normally

If the valid bit is NOT set (page fault):

Trap to the operating system
* OS handles the page fault (more on this shortly)

## Contiguous Memory Allocation

<img width="343" height="206" alt="image" src="https://github.com/user-attachments/assets/8c9a1fa6-b319-41b8-9be1-560ba8c03292" />

## Variable-partition scheme

Allocation is based on:
* First fit
* Best fit
* Worst fit


Issue arises!
* External Fragmentation

<img width="358" height="346" alt="image" src="https://github.com/user-attachments/assets/bbc1e6c3-c022-46d0-8da3-6a35c5c248e3" />


## Fixed-sized partitions

Issue arises!
* Internal Fragmentation

<img width="469" height="426" alt="image" src="https://github.com/user-attachments/assets/891c3a2c-4106-49e6-bdf4-57b154933441" />

## Paging 

permits the physical address space of a process to be noncontiguous, 4KB.

The page table is the data structure that maps virtual pages to physical frames. Each process has its own page table.
A simple page table entry contains:

Frame number: where this page is located in physical RAM

Valid bit: is this page currently in RAM?

Dirty bit: has this page been modified?

Reference bit: has this page been accessed recently?

Protection bits: read, write, execute permissions

<img width="517" height="401" alt="image" src="https://github.com/user-attachments/assets/0377a00f-c0a3-41be-907e-61003cbbdd77" />

## Process Memory Layout:

`Virtual Address = Base Address + Offset`

Example:
```
Base Address:    0x0000000140000000
Offset:          0x0000000000001234
Virtual Address: 0x0000000140001234
```

<img width="600" height="357" alt="image" src="https://github.com/user-attachments/assets/c0b8efef-36ea-4324-9603-88125711e790" />



## Translation Look-Aside Buffer

`Virtual Address = Base Address + Offset`

Example:
```
Base Address:    0x0000000140000000
Offset:          0x0000000000001234
Virtual Address: 0x0000000140001234
```

<img width="517" height="287" alt="image" src="https://github.com/user-attachments/assets/711c87be-9602-43d8-9093-56acaff4d249" />


## Memory Pages / Swapping

<img width="482" height="368" alt="image" src="https://github.com/user-attachments/assets/15d30bfb-c6e4-4e76-ba8d-16d38b14aae2" />










