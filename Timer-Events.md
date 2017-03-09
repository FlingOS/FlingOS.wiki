Events can be periodic or not and are registered using the corresponding system call. The handler method is called from within the timer interrupt handler so memory cannot be allocated during it and minimum execution time should be consumed.

Example:

```
using Kernel.Consoles;
using Kernel.Framework;
using Kernel.Framework.Processes;

class DriverTask
{
    public static void Main()
    {

...

        BasicConsole.WriteLine("Driver > Registering periodic timer event...");
        int EventId;
        // 500000000ns = 0.5s
        if (SystemCalls.RegisterTimerEvent(TimerEventHandler, 500000000L, true, out EventId) != SystemCallResults.OK)
        {
            BasicConsole.WriteLine("Driver > Failed to register timer event!");
        }

...

    }

    private static void TimerEventHandler(IObject state)
    {
        BasicConsole.WriteLine("Driver > Timer event!");
    }
}
```