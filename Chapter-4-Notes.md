# Operating System Fundamentals

- An operating system (OS) provides a consistent environment for other software to run.
- The OS is the interface between applications and system hardware.
- Users can give instructions via input devices (keyboard and mouse).

## Application

- An application is a piece of software used to accomplish a specific task.
- Applications are written for a specific OS on which they will run.
- Applications made to run on Windows (an example of an OS) will not run on Mac (Apple's own OS).

## Driver

- A driver is a very specific application written to instruct the OS on how to use a specific piece of hardware.
- Every piece of hardware has its own driver. Everything from a printer to your mouse has a driver.

> Note: There is a chapter called "A Brief History of Operating Systems." It was not covered as it will not be tested, but you can review it on your own time.

## Basic Functions of Operating Systems

Some key vocabulary for this section:

- **Kernel**
  - The central part of the OS.
  - Controls all actions of the OS (including input and output).
- **Version**
  - A particular revision of a piece of software.
  - Normally defined by a version number.
    - Example: The current version of Notepad++ is 8.8.7.
- **Source**
  - The actual code that defines how a piece of software works.
  - Computer systems can be open source or closed source.
    - Open source means anyone can view/modify the code, either for free or at a cost.
    - Closed source means only the owner and/or developer can view or modify the code.
- **Shell**
  - A program that runs on top of the OS and allows users to issue commands through menus.
  - Shells make the OS easier to use by creating a user interface.
- **Graphical User Interface (GUI)**
  - A method of communicating using graphical images/interface.
  - A GUI allows users to use mouse, touchpad or other tools in addition to the keyboard.
- **Cooperative Multitasking**
  - Allows computers to run multiple applications at the same time.
  - Depends on the application to be responsible for using the processor then freeing it for access for other programs.
  - If one program gets stuck, it stops all other programs from working properly.
- **Preemptive Multitasking**
  - A multitasking mehtod in which the OS allots each application a certain amount of processor time and focibly takes control and give another application access 
  - If an application crashes, the OS takes control of the processor and gives it to the correct program. 
  - Programs can still crash but it does not stall the entire system. 
    - Used in current OS versions
