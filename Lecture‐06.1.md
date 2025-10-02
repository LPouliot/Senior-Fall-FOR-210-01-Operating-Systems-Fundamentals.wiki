# 32-bit and 64-bit System

## A process’ address space

<img width="558" height="542" alt="image" src="https://github.com/user-attachments/assets/bc5f7a85-3308-405c-9bf8-2627bec82a32" />

## 32-bit & 64-bit system

What Makes a Computer 32 or 64-Bit

1. The programs

1. The OS

1. The CPU
* 2^32 ~ 4 GB
* 2^64 ~  16 exabytes


The CPU and OS affect the level above them

32 - otherwise known as 86

64 - otherwise known as 86-64

For RAM: 

* 2^32 adresses = 4 GB

* 2^64 addresses = 16 exabytes 

<img width="4032" height="3024" alt="image" src="https://github.com/user-attachments/assets/f99880fa-c497-4fea-8d26-994678e43373" />

<img width="875" height="652" alt="image" src="https://github.com/user-attachments/assets/200c145c-46c8-4e6c-bd12-7d8eaa9c4562" />

## 32-bit & 64-bit Windows

Where you can see the difference

<img width="766" height="441" alt="image" src="https://github.com/user-attachments/assets/bfc54450-e3d7-48b5-8e11-00dcab42036a" />

<img width="700" height="426" alt="image" src="https://github.com/user-attachments/assets/be14f619-1716-460a-8360-c25f44c7cf0c" />


## API call of 32-bit application on a 46-bit system

<img width="585" height="512" alt="image" src="https://github.com/user-attachments/assets/a6085f74-975e-4ed8-833f-7738c2ffa18c" />

## 32-bit (× 86) virtual address space

<img width="784" height="249" alt="image" src="https://github.com/user-attachments/assets/c844dc83-2b14-4aff-a6cc-da305a6b021b" />

## 64-bit (× 64) virtual address space

<img width="833" height="200" alt="image" src="https://github.com/user-attachments/assets/0726282e-4307-466c-9ce4-9a3ae2cdb418" />


## Address Space Layout

Summarizes everything 

The 128TB limit in 64-bit systems isn't actually a fundamental limitation of 64-bit architecture - it's an implementation choice based on practical considerations. Here's why:

**Theoretical vs Practical Limits:**

Full 64-bit Addressing:
* 2^64 = 18,446,744,073,709,551,616 bytes = 16 exabytes (16 million terabytes). This is the theoretical maximum

* Why Not Use All 64 Bits? Current x86-64 implementations only use 48 bits for addressing:

* 2^48 = 281,474,976,710,656 bytes = 256 terabytes addressable. Only 48 bits actually used out of 64

**Reasons for the 48-Bit Limit:**

1. Hardware Complexity
* Full 64-bit address buses are expensive and complex
* More address lines = more transistors, power, cost
* 48 bits provides plenty of headroom for decades

2. Page Table Size
* With 64-bit addressing, page tables would be enormous:
* 4-level page tables handle 48-bit addresses
* 5-level page tables needed for more (only recent CPUs support this)
* Memory overhead for page tables would be impractical

3. No Current Need
* 256TB is far beyond what any current system needs
* Most servers have 1-2TB RAM
* High-end systems might have 24TB
* We're nowhere near the 256TB limit

<img width="679" height="282" alt="image" src="https://github.com/user-attachments/assets/7bd5cf49-d4b8-4ae0-bf2e-a400ad326741" />
