## What does this page explain?

FlingOS is a fairly fully featured OS and as such, it's rather complex. This document aims to explain how the OS works in sufficient depth that the code makes sense and you can start to work on the system.

*Please note: This article assumes you are already familiar with how operating systems work in general and terminology surrounding x86 operating systems. This is the place to start if you want to understand FlingOS in detail, but not if you want to understand OS development or creating your own OS.* ***For creating your own OS, please see the [Getting Started](http://www.flingos.co.uk/docs/reference/Getting-Started/) and the FlingOS video series instead.***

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

The Kernel Task (henceforth meaning the `Main` method) first outputs helpful debug messages to the `BasicConsole` (which outputs to COM1). It then sets up FIFO queues for deferred system calls. Since memory cannot be allocated during an interrupt handler (a.k.a. a 'critical' interrupt handler, as opposed to a 'deferred' interrupt handler) the queues are set up as a pair. 

One of the queues (the `Unqueued` queue) holds blank, pre-allocated `DeferredSyscallInfo` objects. When a deferred system call interrupt occurs, the critical system call handler is called. This dequeues a blank `DeferredSyscallInfo` object from the `DeferredSyscallsInfo_Unqueued` queue, fills it in with the relevant information and pushes it onto the `DeferredSyscallsInfo_Queued` queue. The `DeferredSyscallsThread` (explained later) pops from the `DeferredSyscallsInfo_Queued` queue, processes the deferred system call, wipes the object and then puts it back on the `DeferredSyscallsInfo_Unqueued` queue. At the time of writing, this means the system can cope with a maximum of 256 deferred system calls at any one time. This may be a source of system failure when high system call throughput is required.

After initialising the deferred system call queues, the kernel task initialises the Interrupt Service Routine (ISR) handlers that it wants to handle (ISR#48 is the system call interrupt). By default, system calls do not cause a context switch when the interrupt occurs.

Next, the kernel task registers as the handler for particular system calls. The kernel task registers itself as the main handler for the majority of available system calls.

Lastly, the kernel task forces a GC cleanup, as it is a good moment to clean up objects left over from the early parts of initialisation. Up to this stage, a GC thread has not been running, so no GC cleanup has occurred. As such, the fixed heap is close to being fully allocated. The kernel's initial fixed heap has been carefully sized as a result of experiment to make sure all early stage initialisation objects can be allocated. The final stage of kernel task initialisation is to start the GC thread for the kernel. After this point, kernel memory is being cleaned up as expected.


## Driver and Service Initialisation

This stage involves starting various drivers and services. Most of these run as separate processes. These drivers and services are started in a carefully chosen order, in order to ensure the system comes up cleanly and no driver or service tries to access another driver or service that hasn't yet been started.

The first service that is started is a new thread within the Kernel Task. This thread is the `DeferredSyscallsThread`. Since memory cannot be allocated during an interrupt handler, some system calls have to be deferred to a later time when they can be handled by the Deferred System Calls thread. This is what the Deferred Syscalls Info queues are used for. 

For example, a Create Process system call would trigger the system call interrupt (ISR#48). The Create Process system call requires memory allocation, so the caller thread is put to sleep and the information about the system call is placed on the `DeferredSyscallsInfo_Queued` queue. Later, the Deferred Syscalls thread dequeues the information object, processes the deferred system call and then wakes the original caller thread (which was slept while the deferred syscall was waiting). A large number of the available system calls are deferred. Deferred system calls are seamless/invisible to the calling thread, aside from the additional latency.

The Deferred Syscalls thread is integral to the whole system. Without it, the system cannot operate. As such, it is the most important part of the Kernel Task and has to remain very stable and capable of coping with errors and unexpected events. Debugging deferred system calls can be tricky, more so than standard concurrent debugging problems, because of how critical its operation is. Suspending the deferred syscalls thread in the debugger can lead to total system lockup.

The next service started is the Idle Process. This process is of vital importance. The scheduler assumes that there will always be at least one valid, running (not suspended, waiting or terminated) process with at least one running thread. This is a necessary assumption. In order to ensure this is always the case, the Idle Process is created. It contains a simple infinite loop that outputs alternately the numbers 1 and 2 to the top-right corner of the screen. A more advanced system would not output anything. 

The Idle Process is 'zero timed'. This means that it has the lowest priority. It only executes when no other process/thread of the system requires processing time. A useful effect of this is that a user can identify when the system is idle based on whether the 1/2 are flickering in the top-right corner of the screen. If it is flickering, the system is idle. If it is not flickering, the system is busy i.e. another process/thread is demanding execution time. This is helpful in identifying when the system has reached a fully loaded / stable state and/or when the system has crashed. If the system appears idle (no I/O to devices or serial port or screen) but the 1/2 isn't flickering, then the system has crashed/hung somewhere. It is best to check COM1 for outputted errors or to determine where in the system an infinite loop (or similar) may be occurring.

Next, the VGA driver is initialised. This does not run as a separate thread. For now, the Kernel Task and the Window Manager Task share responsibility for managing the VGA configuration. In future, the Window Manager service (or a graohics driver) will claim the VGA device (via the relevant system calls) and then handle VGA I/O and config.

Next, the Device Manager is initialised. The Device Manager is a service managed by the Kernel Task. At the time of writing, it does not require its own thread. Instead, calls to the Device Manager are made through system calls which triggers processing.

At this stage, the `BasicConsole`'s Primary Output is disabled. The Primary Output of the `BasicConsole` is the screen. The Secondary Output is COM1. The secondary output (COM1) remains enabled, so anything printed through the Basic Console is printed out to the COM1 serial port. It is recommended that a VM is configured with COM1 outputting to a file, which allows it to act as a log for use in runtime and after-the-fact debugging. It is also the best source of information about what the system is doing and what order things happen in.

Note: Many files in FlingOS have `#define`s at the top with the word 'TRACE' in them. Enable these definitions (usually be removing the corresponding `#undef`) to switch on (often lots) of output to `BasicConsole` (i.e. COM1) about what the code in that file is doing. Remember to recompile after changing a `#define`. Be aware that lots of debug output like this can severely slow down the system. For example, turning on the output of the scheduler makes the system so slow that it never completes early stage initialisation. But, for example, turning on the `PipeManager` trace output can be very helpful for debugging Inter-Process Communication (IPC) issues.

Next, the Window Manager service is started. This handles displaying stuff to the screen and handling/routing keyboard input to the current application/driver/service (any process can open a 'window'). Use Alt+Tab to switch between windows. At the time of writing, the first window is always blank, the second window is the Kernel Task and the remaining 7 windows (once fully loaded state is reached) are a variety of tasks (described below) that do not accept input.

Once the Window Manager has been started, the Kernel Task creates a File Manager Thread. This is deliberately started ahead of the File System Driver so that it can pick up on any and all notifications that the File Systems Driver may produce. The File Systems driver is then started. 

Lastly, the Device Info service and the System Status application are started.

Note that for each driver/service process started above, the Kernel Task waits for that process to report that it is ready (via a global, system-wide semaphore) before moving on to starting the next driver/service. This ensures everything starts up in order, cleanly.

## Device Detection and Initialisation

At this point the system is running in a fully multi-tasking state. As such, the sections below describe things that are happening in many different processes/threads. As a reader you may need to think carefully (in combination with the information about driver/service initialisation above) to work out exactly which thread is doing what. Also, because most of this deals with devices and file systems, there is a lot of inter-dependency and thus inter-process communication (IPC) to deal with. 

### Inter-Process Communication

This is a short description of what FlingOS does for IPC. It is not like most other systems in the world and it's not the most efficient mechanism. It is fairly clear-cut though and makes everything stable and clear.

FlingOS has two forms of IPC: Message Passing and Pipes. Pipes are not like Unix or Windows pipes. Pipes do not use 'files'. 

#### Message Passing

Message Passing is fairly straightforward - the receiver must have registered for the Message Receive system call and then any process can try to send it a message. The receiver is told which process sent the message. Messages can be up to 8 bytes (two lots of 4 bytes). The receiver is not required to provide a response. Message passing in FlingOS is a "fire and forget" mechanism as far as the sender is concerned. The receiver is interrupted in order to receive the message i.e. message passing is not deferred.

#### Pipes

Pipes are a bit more complicated but can be shortly summarised. FlingOS Pipes are uni-directional, blocking or non-blocking, in-order, guaranteed-delivery, buffered, untagged pipes. Each pipe consists of an inpoint and an outpoint. An outpoint is made available by a process and then any other process can attempt to connect an inpoint to it. At the time of writing, 'close' system calls had not been planned or implemented. (FlingOS generally doesn't support shutdown/cleanup of allocated resources yet). An outpoint can accept a fixed number or an unlimited number of connections. Connections (from 'inpoints') must be for the same class and subclass as the inpoint. 

It is important to note that "inpoints connect to outpoints" and not the other way round. The ensures that processes always choose where to receive data from which ensures a level of inter-process trust is maintained within the system design. 

There can only be one outpoint of a given class and subclass per process (but it can accept more than one pipe connection). Each pipe is identified by a unique number which is given to both the sender and receiver processes. It is possible for a process to wait for a connection to be made to one of its outpoints.

Extensive use is made of pipes to pass data between processes. Pipes are very effective for large blocks of data which can be buffered. Pipes are not the best mechanism for small chunks of data (though at the time of writing, the Window Manager makes effective use of them for outputting keyboard keys to processes.


### ATA devices

See `Kernel.Tasks.Driver.ATADriverTask` for the `Main` method of the process which handles ATA devices. The ATA Driver is started by the `DeviceShell` which executes from the `DeviceInfoTask`. 

The ATA Driver creates a 'virtual console' which is a connection to the Window Manager. The Window Manager allocates a new console for the task, which can be accessed by Alt+Tab.

The ATA Driver calls the `ATAManager.Init()` function which  searches for PATA and PATAPI devices only (at the time of writing, SATA is detected but not supported). Master and Slave drives on both Primary and Secondary channels are supported. Each detected disk is registered with the Device Manager (via system call) and (in the same system call) marked as 'claimed' by the ATA Driver (see `PATA` constrcutor for where devices are initialised as 'claimed').

A process claims a device, which gives it exclusive access to and control of the device. The Device Manager maintains a list of all devices and which processes have claimed them. At the time of writing, claims to devices were not enforced by the system, meaning rogue access is possible.

Storage Controllers are global to a particular process. A new one is initialised for each process by that process if it requires it. Storage Controllers manage access to disk devices (using pipes). A storage controller is accessed by a File System Manager to gain access to data on the disk. Storage Controllers do not handle partitions, etc. - they are handled at the File System Manager level.

The ATA Driver initialises the Storage Controller (if it finds a disk) and adds each detected ATA disk device to the Storage Controller.

File Systems are discussed in more detail later in this document.

### PCI devices

See `Kernel.Tasks.Driver.PCIDriverTask` for the `Main` method of the process which handles PCI devices. The PCI Driver is started by the `DeviceShell` which executes from the `DeviceInfoTask`. 

The PCI Driver creates a 'virtual console' which is a connection to the Window Manager. The Window Manager allocates a new console for the task, which can be accessed by Alt+Tab.

The PCI Driver calls the `PCIManager.Init` which sets up the various IO ports required by the PCI Driver. It then calls `PCIManager.EnumerateDevices` which enumerates all the devices on the PCI bus, including any bridged devices. All detected devices are registered with the Device Manager - they are not claimed by the PCI Driver. Full device info for each PCI device is gathered at the point of detection.

See [[PCI Devices|PCI Devices]] for how to access PCI Devices.

### USB devices

See `Kernel.Tasks.Driver.USBDriverTask` for the `Main` method of the process which handles USB devices. The USB Driver is started by the `DeviceShell` which executes from the `DeviceInfoTask`. 

The USB Driver creates a 'virtual console' which is a connection to the Window Manager. The Window Manager allocates a new console for the task, which can be accessed by Alt+Tab.

2017-02-25: The USB Driver no longer calls the `PCIManager.Init` - it now uses `PCIVirtualDevice`s properly to access the PCI ports through the PCI Driver Task.

It then starts an 'Update' thread which loops periodically, checking for new devices on the USB bus. This is the easiest but not the most efficient way of checking for USB devices. A better implementation would utilise USB interrupts to detect when devices are attached/removed from the system (though support for this is available).

The USB Driver then calls `USBManager.InitHCIs` which enumerates all the USB Host Controller Interface devices on the PCI bus, using the Device Manager system calls to obtain a list of detected USB devices. This is done by claiming each PCI device in turn, checking to see if it is a USB HCI device, then either keeping the claim or releasing it if the device is not a USB HCI device.

New HCI device instances are then initialised for each accepted PCI device. These are registered with the Device Manager and claimed by the USB Driver. Each HCI device is 'started' and then USB devices attached to that HCI are detected.

There is not enough space in this article to go into the rest of the details of operation of USB. 

Each USB Device that is detected is registered with the Device Manager and claimed by the USB Driver. In future, this will change as each USB Device will require a separate driver, but at the time of writing the USB Driver does not support requests from other processes. The USB Driver is capable of managing generic Mass Storage Devices (MSDs) which it adds to its own Storage Controller. This makes USB Sticks (USB MSDs) available to any File System Manager.

### Other Devices

See [[I/O Ports|IO Ports]] for more information on how I/O Ports are managed and how you can access them.


## Stable State / Normal Operation

### Windows

### Shells

### File Systems

See [[File Systems|File Systems]] for information about how file systems work internally and how to access them.