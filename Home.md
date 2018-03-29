# PowerShell Window Multi threading

### PowerShell Multi-threading without Runspaces & .NET
Microsoft introduced "runspaces" to implement sessions within PowerShell. This would seem to be the way to go for implementing any sort of multi-threading of PowerShell scripts. As you work with runspaces, however, you begin to understand how difficult it is to troubleshoot code that is not executing properly. Visually, you don't actually see error messages, rather it is all captured in the existing session state. While you can access the error messages through the session, it doesn't actually provide a real time troubleshooting approach. While you may be able to use error handling to log every error message and report on the errors, Real-time development and troubleshooting of the script itself becomes very frustrating quickly.

Also, as you are working with third party modules, such as VMWare's PowerCLI, you'll note that it doesn't work well with runspaces. PowerCLI is designed to work within a singular app domain, and singular processing of operations. We noticed that when you are running multiple runspaces of the same code, PowerCLI CMDlets were skipping sections of code and proceeding before a result was provided back to the PowerShell Window. In a singular runspace, it would work perfectly. Multiple runspaces is where the problems would occur. This is a result of runspace sessions still running under a singular app domain, while still in their own containerized session. This doesn't work well with PowerCLI. 

### Parent/Child Process Solution
Lets face it. Not every person that will be developing PowerShell scripts will be senior level developer. While we know that this solution isn't "optimally efficient" we also know that the simplicity behind the design might actually solve the problems faster than trying to work through runspace limitations.

![](https://github.com/brentblawat/PoshWindowMT/blob/master/window.png)
We propose a fairly easy solution to the multi-threading 
