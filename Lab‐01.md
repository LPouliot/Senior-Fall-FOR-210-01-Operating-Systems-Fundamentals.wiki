# Introduction to Operating System - Windows

***

## Overview:

This lab should allow students to go find the specs of the OS they are using, what devices are being used, etc. This is just a basic activity to be done.

*** 

## Task #1: Gather information about your system

Identify your computer specs related to the intro to OS we covered in class.

Follow one of these steps and then answer the following questions

1. For Windows 10, click on the Windows Start button. Then click on Settings.  In the Settings menu, click on System. Scroll down and click on About. 

1. Another way to see this information is to click Right-click on This PC, then select Properties, and from there select the About option.

### `What is your Device name`
The following device name is _IRE-117-20.champlain.edu_, which was located within the Windows 11 About settings, specifically within the Device specifications.

<img width="546" height="582" alt="image" src="https://github.com/user-attachments/assets/1845baf9-1311-4c6e-b164-f57a34075988" />


### `What is the used Windows version?`

The Windows version is 24H2, which was located within the Windows specification, About System settings. 

<img width="547" height="448" alt="image" src="https://github.com/user-attachments/assets/a62688a6-be4c-4f95-8735-b0eab5c217af" />

### `What is the Windows build number?`

The Windows build number is 26100.4946, which was located within the Windows specification, About System  Settings 

<img width="543" height="440" alt="image" src="https://github.com/user-attachments/assets/64755cc5-358d-4f53-888f-c378b2882995" />

### `What is the processor used on your system?`

The processor used on my system is the 13th Gen Intel(R) Core(™) i9-13900k, which can be found within the system’s about page. 

<img width="768" height="178" alt="image" src="https://github.com/user-attachments/assets/760116f0-d629-4528-a0c6-ab4bdb5599de" />


### `How much RAM space do you have in your machine?`

The amount of RAM in my machine is 64.0 GB, which is listed within the system’s about page. 

<img width="763" height="187" alt="image" src="https://github.com/user-attachments/assets/abe19095-8d89-4b30-90f2-680cdbb23f29" />

***

## Task #2: Using Windows commands to gather information about your system

In this task, you will identify your computer specs using the Windows command line:

* Run the command line (cmd.exe). Then type the command winver to view the Windows version information.

### `Provide a screenshot of your operating system version.`

Through the command winver, I was able to locate the operating system’s version, which is 24H2 (OS Build 26100, 4946). 

<img width="475" height="568" alt="image" src="https://github.com/user-attachments/assets/eeae62b8-aabe-4024-9d08-476f14c2da3d" />

In the command line, type the command dxdiag to view the hardware specifications. if you are prompted with a message to check if the drivers are signed, choose yes.

### `What is the BIOS/firmware version on your device?`

The BIOS/firmware version on the device is SOJKT28A, which can be found within the DirectX Diagnostic Tool, and can easily be accessed through the command dxdiag. 

<img width="712" height="603" alt="image" src="https://github.com/user-attachments/assets/deec44b8-f7ce-4a82-8268-1317243fe330" />

### `What is the chip type of your display?`

The chip type of my display is Intel(R) UHD Graphics Family, which is located in Display 1 within the DirectX Diagnostic Tool. 

<img width="772" height="636" alt="image" src="https://github.com/user-attachments/assets/529332ac-b043-4b6a-b3f2-f5bdb63a5ac2" />

### `List the attached input devices on your system.`	

The following attached devices on my system were the Mouse and the Keyboard. This was located within the DirectX Diagnostic Tool. 

<img width="695" height="590" alt="image" src="https://github.com/user-attachments/assets/40790a28-cd1b-4fc8-9b90-5ba63a4d7a39" />

### `Save all information as a text file on the D drive.`

I currently do not have a D drive, but an H drive instead.

<img width="777" height="317" alt="image" src="https://github.com/user-attachments/assets/662af232-8235-4437-aa7b-dc1a0d4e1749" />

In the command line, type the command msconfig to check the system configuration information

### `Launch the command line from the tools tab`

<img width="643" height="532" alt="image" src="https://github.com/user-attachments/assets/b3604bd4-1d8f-4058-afda-cf1c084ee452" />


### `How can you view the system properties?`

To view system properties, you must click on the tool tab within the System Configuration information program, then scroll down until you can see System Properties. Once that is clicked, there is an option to launch the program. It also displays where this program can be found within the computer’s file system. 

<img width="700" height="561" alt="image" src="https://github.com/user-attachments/assets/68587fa9-72d4-42b1-90b5-32f52d6b1d52" />

### `How can you view the system information, similar to when you type winver command?`

To view system information, it follows the same procedures as the question above. You must click on the tool tab within the System Configuration information program, then scroll down until you can see System Information. Once that is clicked, there is an option to launch the program. It also displays where this program can be found within the computer’s file system. 

<img width="705" height="567" alt="image" src="https://github.com/user-attachments/assets/ba50c770-1556-4791-8a04-c6ef079c64b8" />

### `What other important information can you get out of msconfig?`

There are multiple tabs found within the System Configuration program. This includes General, Boot, Services, Startup, and Tools. 

### `General:`
* Gives options for the user to select different startups. 
* Normal startups include loading all drivers and services 
* Diagnostic startup only includes basic services and devices
* Selective startup gives the option between system services, startup items, or default configurations. 

<img width="595" height="397" alt="image" src="https://github.com/user-attachments/assets/4780c610-338c-4cc9-b987-fe88411caf77" />


### `Boot:`
* Gives options for a specific OS to boot up
* Has options to decide to boot up specific information during the startup and to make all options permanent.

<img width="622" height="415" alt="image" src="https://github.com/user-attachments/assets/428bd677-14db-43a5-8c69-48a1481280bc" />

### `Services:`
* Displays all of the applications within the OS, describes who the manufacturer is, the status, and if it was disabled. 

<img width="598" height="396" alt="image" src="https://github.com/user-attachments/assets/954acd32-b0cf-42a5-835a-09c9a6754b10" />

### `Startup:`
* Shows applications that run when the OS is booted up. Another method to pull up the task manager 

<img width="596" height="405" alt="image" src="https://github.com/user-attachments/assets/0b70221a-4e99-4629-a816-1af58bc4e9aa" />

### `Tools:`
* Displays all of the tools the OS provides, along with the description of what each tool provides.
* Also displays where the tool can be found within the file system
* Gives an option to launch the tool.

<img width="691" height="463" alt="image" src="https://github.com/user-attachments/assets/fe093413-7ecc-44c0-b241-ff35e7f930da" />















































