Accessing PCI devices is managed through the `PCIManager` and thus the `PCIDriverTask`. Processes other than the `PCIDriverTask` should not use the `PCIManager` directly. Instead, they should follow these steps to detect and claim a particular PCI Device:

1. Obtain a list of available devices from the kernel
2. Enumerate devices. For each device: 
   1. Check the device type (Class=Generic, SubClass=PCI)
   2. (Attempt to) claim the device from the system (this is necessary to gain access to the device's `Info` values)
   3. Call `DeviceManager.FillDeviceInfo` to obtain the `Info` values of the device
   4. Create a `PCIVirtualDevice` from the device's `Info`
   5. Check if the device Header Type, Class Code and Subclass match the desired values:
      1. True: Create a `PCIVirtualNormalDevice` (or similar) for the device and store it for later use
      2. False: Release the PCI Device
3. Process claimed/stored devices

It is also recommended that if the process intends to re-enumerate available devices at any point, the process caches the IDs of the enumerated devices to save time later on. Loading PCI information is a slow process. 

Lastly, creating a `PCIVirtualDevice` may result in a `NotSupportedException` if the PCI Driver Task has not fully initialised at the point when you try to access it. This exception can be safely caught and ignored. You should re-attempt creating the `PCIVirtualDevice` some time later (10 seconds or so). If `NotSupportedException` is thrown more than 5 times, it is likely that the system has failed in some way (the PCI Driver Task may have crashed). In which case, the user needs to restart the system. If you are never able to connect, something is very broken and you need to debug the system.

The following code shows how to detect USB HCI devices and safely claim them for the USB Driver Task. No other surrounding code is required. This code can easily be adapted. 

```cs
using Kernel.Devices;
using Kernel.PCI;

...

private static UInt64List DeviceIdsChecked;

...

List AllDevices = DeviceManager.GetDeviceList();
//BasicConsole.WriteLine((String)"InitHCIs: Device count: " + AllDevices.Count);
List HCIPCIDevices = new List();
for (int i = 0; i < AllDevices.Count; i++)
{
    Device aDevice = (Device)AllDevices[i];
    if (!aDevice.Claimed && DeviceIdsChecked.IndexOf(aDevice.Id) == -1)
    {
        DeviceIdsChecked.Add(aDevice.Id);

        if (aDevice.Class == DeviceClass.Generic && aDevice.SubClass == DeviceSubClass.PCI)
        {
            //BasicConsole.WriteLine("USBManager: Claiming potential device...");
            if (DeviceManager.ClaimDevice(aDevice))
            {
                bool release = true;

                //BasicConsole.WriteLine("USBManager: Filling device info...");
                if (DeviceManager.FillDeviceInfo(aDevice))
                {
                    //BasicConsole.WriteLine("USBManager: Creating PCI Virtual Device...");
                    PCIVirtualDevice pciDevice = new PCIVirtualDevice(aDevice.Info[0], aDevice.Info[1], aDevice.Info[2], (PCIDevice.PCIHeaderType)aDevice.Info[3], (byte)aDevice.Info[4], (byte)aDevice.Info[5]);
                    
                    if (pciDevice.HeaderType == PCIDevice.PCIHeaderType.Normal)
                    {
                        //0x0C = Serial bus controllers
                        if (pciDevice.ClassCode == 0x0C)
                        {
                            //0x03 = USB controllers
                            if (pciDevice.Subclass == 0x03)
                            {
                                pciDevice = new PCIVirtualNormalDevice(aDevice.Info[0], aDevice.Info[1], aDevice.Info[2], (PCIDevice.PCIHeaderType)aDevice.Info[3], (byte)aDevice.Info[4], (byte)aDevice.Info[5]);

                                pciDevice.LoadRemainingRegisters();
                                HCIPCIDevices.Add(pciDevice);
                                release = false;
                            }
                        }
                    }
                }
                else
                {
                    BasicConsole.WriteLine("Error! USBManager couldn't fill PCI device info!");
                }

                if (release)
                {
                    //BasicConsole.WriteLine("USBManager: Releasing device.");
                    if (!DeviceManager.ReleaseDevice(aDevice))
                    {
                        BasicConsole.WriteLine("Error! USBManager couldn't release PCI device!");
                    }
                }
            }
            else
            {
                BasicConsole.WriteLine("Error! USBManager couldn't claim PCI device!");
            }
        }
    }
}
```