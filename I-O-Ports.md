I/O Ports are a tricky thing in x86. They are built into the system and are devices treated specially. Unlike devices from a PCI or USB bus, I/O Ports are always present and relate to devices attached to the system, which can vary between different systems.

I/O Ports in FlingOS are centrally managed and "soft" claimed. "Soft" claimed means that every process in the system can (in theory) access any I/O Port it likes - the OS does not use the x86 processor features to enforce I/O Port access. But, it is intended that driver writers will (try to) claim I/O Port devices from the system.

Using the `Kernel.Devices.IOPort` will handle this interaction with the kernel for you. The constructor of `IOPort` will automatically attempt to claim the desired I/O Port device. A `NotSupportedException` is thrown if the device cannot be claimed (most likely because another process in the system has already claimed the port).

Also be aware that you can only create one instance of `IOPort` per port number. This means you must globally share an `IOPort` instance within your process. Trying to create a second instance of `IOPort` for a port number you have already created an instance for will result in a `NotSupportedException` because the device is already claimed by your process so cannot claim it a second time.

The following code shows how to gain access to an I/O Port:

```cs
using Kernel.Devices;

...

void Demo()
{
    // PortA = Port 0xFF
    IOPort PortA = new IOPort(0xFF /* Port Number */);

    // PortB = Port 0x10F
    IOPort PortB = new IOPort(0xFF /* Port Base Number */, 0x10 /* Offset to desired port */);

    // PortC = Port 0x10F
    IOPort PortB = PortC; // Don't create a new port instance for an already used port number!
}
```