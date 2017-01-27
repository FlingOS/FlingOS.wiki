## What does this page explain?

FlingOS is a fairly fully featured OS and as such, it's rather complex. This document aims to explain how the OS works in sufficient depth that the code makes sense and you can start to work on the system.

## System Overview

FlingOS is a largely automatic system. At the time of writing, this means that user input (at runtime) is limited. There is a complete Window Manager system and user input system, but all the commands are currently broken. They were created when FlingOS was a single tasking system. The final stages of the transformation to a multi-tasking OS are in progress and by the end, the commands will be implemented again. 

The system goes through several stages between powering on and reaching a usable state:

1. Boot
2. Kernel initialisation
3. Kernel task initialisation
4. Driver and Service initialisation
5. Device detection and initialisation
6. Usable state reached: Drivers, services and apps operate in the stable system

Note that due to limitations with the GC (it's a reference counting GC so can't detect referential loops) the system generally runs out of memory or encounters a catastrophic error within 10 to 30 minutes of powering on. The longest ever up time while retaining full operation was 26 hours but that only works if you stop the periodic, repetitive activity of some of the system services.

Of these stages, Boot, Kernel Initialisation and Kernel Task Initialisation are very short (and are a very small amount of code). Driver and Service Initialisation is complex with a lot of inter-dependency and the order of initialisation is crucial. 

Complexity and length of time taken for Device Detection and Initialisation is dependent upon the device in question. Timers are very simple and take little time at all. USB, ATA and PCI are much more complex and require between 30 seconds and minutes to completely load (depending on system/VM speed and number of attached devices). 

## Boot

The boot stage is fairly straightforward. FlingOS is built for old-style BIOS based systems and uses Syslinux. Syslinux is a Multiboot compliant bootloader. The boot stage of FlingOS is written entirely in assembly code and can be found in the ASM folder of the main Kernel project: LoadSequence.x86.asm

The FlingOS Drivers Compiler is the main compiler for both drivers and the kernel. It allows for an assembly code plugging system. More detail can be found in the article about the compiler (currently on the website).

LoadSequence starts with the Multiboot header. This is followed by allocations of space for important tables used by an x86 processor. The code following the table is the code that the bootloader calls to start the OS. This code initialises the processor to a stable state. 

Between each part of processor initialisation, the Load Sequence uses VGA Text-mode (default VGA mode on x86) to display a screen of a solid colour. Usually this happens so fast that the user cannot see it. If the system crashes during initial loading, the last solid colour shown inidicates how far through the load sequence the system was when it crashed.

The Load Sequence also sets up a temporary paging system so that the OS can jump into higher-half execution mode. At this stage it starts to output messages to the screen instead of solid colours. 

The Load Sequence code now sets up a load of macros which are used to create interrupt handlers for all of the x86 interrupt numbers including IRQs. These are then installed into the IDT (space allocated as described above: 'important tables').

The code skips over the interrupt handlers, initialises the IDT and then jumps `to __MAIN_ENTRYPOINT__:`. This calls the static constructors of the system (anything in C# which was declared 'static example_type_name() { ... }' within a class). At this stage the system is ready to start executing C#.

Most of the functions in LoadSequence.*.asm cannot be called from C# directly. They are imported in Boot.cs. 


## Kernel Initialisation

At this point the OS is executing as single tasking OS. Kernel initialisation focuses on bringing up the systems necessary to switch to multi-tasking. The required subsystems are: memory management, exception handling system, serial interfaces (for early debug message output - full debugger process is initialised later), timer/clock device (PIT), process manager and scheduler. The system also outputs the splashscreen at this point.

Kernel initialisation spawns from two places:

1. Static Constructors 
2. Kernel.cs: Main

### Static Constructors

Kernel.cs:`CallStaticConstructors()`

This function is actually filled in by the compiler. It calls all the static constructors in the correct order to initialise the system. There aren't many of these static constructors that do anything significant. The important ones are listed below.

Kernel.Framework:Heap_Kernel:`static Heap_Kernel()`

This initialises the pre-allocated (a.k.a. 'fixed') heap for the main kernel. It then calls the GC's static Init function which initialises the garbage collector for the main kernel process.

Kernel:`static Kernel()`

This initialises the virtual memory manager.

### Kernel:`private static unsafe void Main()`

This does the remaining work to switch to multi-tasking. It starts by setting up a clean exception handling state for the main method. Though not strictly necessary, this does allow the system to handle early-stage failure using the try-catch block which follows it. 

The Scheduler is then initialised but at this stage the timer device has not been initialised / enabled so that scheduler is inactive. A process for the Kernel is created and the memory space modified to reflect what has already been initialised. This ensures a smooth transition from single-tasking to multi-tasking.

The splashscreen is outputted then the scheduler is 'started', which configures the scheduler to use the (first/only) process and thread of the system. This also 'enables' the scheduler. Lastly, the Programmable Interval Timer (PIT) is enabled.

At this point, the kernel single-task enters an infinite loop thus waiting for the scheduler to context switch to the `KernelTask:Main()` function (which was configured as the entry point for the new process/thread). If all goes well, the system will switch to that main function and never return to Kernel.cs.


## Kernel Task Initialisation

The Kernel Task (in Kernel/Tasks/KernelTask.cs) is long and complex. In an ideal world it would be split into multiple files but at the time of writing, that hasn't happened yet. Kernel Task Initialisation happens in the early stages of the `KernelTask.Main` method.

It is advised that anyone viewing the FlingOS code uses the regions provided to collapse long, useless section of code. It makes it much easier to read/understand.


## Driver and Service Initialisation

## Device Detection and Initialisation

## Stable State / Normal Operation
