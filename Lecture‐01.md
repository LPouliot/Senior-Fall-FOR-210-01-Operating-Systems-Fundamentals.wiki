# Operating System Fundamentals
## Introduction

***

## Operating System

Program that manages the computer hardware. 

It also provides a basis for application programs and acts as an intermediary between the computer user and the computer hardware.


## Architecture Overview

<img width="621" height="549" alt="image" src="https://github.com/user-attachments/assets/0ccf2564-ba27-49b8-bbb3-bbedad1f3bc4" />

OS -> Software -> System Programs / Kernel


## Kernel

Part of the operating system

The one program running at all times on the computer

<img width="738" height="631" alt="image" src="https://github.com/user-attachments/assets/241fbf60-382b-4f5a-8c82-0555dba2b554" />


Kernel / Internal Mode
* Not exactly interacted with the user
* has more privilege

User Mode
* Ex: Microsoft Office
* Has less privilege, do not trust the user


## Computer-System Operation

<img width="743" height="398" alt="image" src="https://github.com/user-attachments/assets/d9864816-bfd9-42b7-8ced-7a764223c9bf" />

Everything is stored on the disk 

RAM - random access memory, temporarily stored 

Disk information moves to the RAM 


## POST (Power On Self Test) Routine

<img width="746" height="186" alt="image" src="https://github.com/user-attachments/assets/3e627f0a-db0d-40db-90fd-09b98cc17b14" />

Ram, Disk, and PC hardware are connected via the motherboard 
* Motherboard has firmware (a software that controls the motherboard. It's a small program)
* * Firmware checks if everything is working, if it is, it will start the operating system 

All operating systems are stored within the disk 

## Power-On Self Test (POST)

Before it loads Windows or Linux, BIOS first runs a **Power-On Self Test (POST)** to make sure hardware is working right.

After POST is complete, the PC will start turning on. 

At this point, BIOS finds the _Master Boot Record (MBR)_ to complete the boot.


Partitioning
* Sectioning of the disk for information to be stored 
* * MBR (A part of the disk) - defines how many partitions are in the disk and the location of partitions. Knows what is located within each partition (for example: the operating system)

## Boot Process

The boot code is loaded from the hard drive

Bootstrapping: The boot code starts the operating system

The operating system loads device drivers and starts services

The operating system completes loading

<img width="678" height="510" alt="image" src="https://github.com/user-attachments/assets/5e25f6b1-a1d4-417b-aa3c-bd8041d6502a" />


## BIOS and Firmware

BIOS (basic input/output) is the motherboard firmware; and tells the computer what drive to boot from, how much RAM you have, and controls other vital details like CPU frequency. 


You can access the BIOS menu to change your boot order.

<img width="493" height="326" alt="image" src="https://github.com/user-attachments/assets/6b4a7a92-5e42-41a0-809a-4c1ae02849fc" />

## BIOS

<img width="714" height="533" alt="image" src="https://github.com/user-attachments/assets/81ae19ef-805e-4e23-a758-6dff8735273a" />


## BIOS and Firmware

The setup program on modern-day computers and motherboards is called UEFI (Universal Extensible Firmware Interface), which supports larger drives and has richer graphical menus than BIOS










