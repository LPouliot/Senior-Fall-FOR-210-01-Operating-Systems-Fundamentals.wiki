# Introduction to Operating System - Linux

***

## Overview:

This lab should allow students to go find the specs of the OS they are using, what devices are being used, etc. This is just a basic activity to be done.

***

## Task #1: Obtain your Linux OS specs

The `uname` command is used to print information about your operating system and your system hardware. 

### `uname -a - to get the kernel name of your machine.`

<img width="777" height="66" alt="image" src="https://github.com/user-attachments/assets/8f242805-f118-4d26-9093-bdf2f80347fb" />


### `uname -n -  to print your system name`
	
<img width="680" height="52" alt="image" src="https://github.com/user-attachments/assets/8f5dcc99-a1ef-4c34-afb9-222225f9656d" />


### `uname -v - get the kernel version of your machine.	

<img width="768" height="61" alt="image" src="https://github.com/user-attachments/assets/049f2d81-8cd7-4f59-9d4f-a3a6336ffbd8" />


## `uname -m - to retrieve your machine's hardware architecture.`
	
<img width="708" height="62" alt="image" src="https://github.com/user-attachments/assets/bb92f562-282a-40e4-83e8-2d6ad62ff7a2" />


### `uname -p - command to print the used processor types on the system`

<img width="681" height="55" alt="image" src="https://github.com/user-attachments/assets/e6694165-2cfa-4261-a1d7-163d3c126b13" />


### `uname -o - command to print the information about my operating system`

<img width="672" height="55" alt="image" src="https://github.com/user-attachments/assets/cd806193-baaa-4252-8cd7-22d4244fcbaf" />

***

## Task #2: More information gathering

### `sudo lshw - print the hardware information of your machine.`

Use sudo lshw | more to view the output page by page. Use q to exit more view.

<img width="773" height="282" alt="image" src="https://github.com/user-attachments/assets/ef3b5a42-82f2-43e5-a707-ac02ff3334a4" />

### `redirection > -  to add the information to the file`

<img width="776" height="98" alt="image" src="https://github.com/user-attachments/assets/7c59c355-7b92-4e1a-896b-77b262d0e879" />

### `Lsblk - command to print out the information about block devices`

It displays all devices connected to the system, including information about partitions and mount points. lsblk -a lists all devices, including empty ones.

https://www.geeksforgeeks.org/linux-unix/lsblk-command-in-linux-with-examples/ 

<img width="711" height="392" alt="image" src="https://github.com/user-attachments/assets/c4fc1563-bb3e-450a-a0c5-e354ef101aa7" />

### `difference between block devices and char devices`

Block devices can be utilized by the operating system to store files and programs. Applications can use this to store data. Blocks of data on a block device are a fixed size, or it may depend on the device type being used. 

Unlike block devices, character devices send data from one place in memory to another through sectioned bytes, which can then be transferred across an OS’s memory space. It is a set of subroutines that control access to the device, with one program can use the device at a time. 

https://www.geeksforgeeks.org/operating-systems/block-and-character-devices-in-operating-system/ 

### `lscpu  - print the CPU information`

<img width="707" height="370" alt="image" src="https://github.com/user-attachments/assets/a701c4bc-30df-4674-9e2d-cfc9b2754944" />

### `free -m - show how much RAM space in Megabytes`

<img width="778" height="85" alt="image" src="https://github.com/user-attachments/assets/5a57c81b-acf8-41c9-974f-cd5fff6362ec" />

### `redirection >> - To not overwrite what was already created in the file`

<img width="778" height="47" alt="image" src="https://github.com/user-attachments/assets/476617bf-bf0a-4f27-9130-d9dd98de47d2" />
























































