# Using Desktop Control to lock,shutdown & restart your desktop

1. Start a WPF or Windows Form Application.
2. Add a copy of DesktopControl.cs file to your project.
3. Make an instance of of DesktopControl class.
````
DesktopControl pc = new DesktopControl();
````
4. To lock Desktop,call the function lockDesktop.
````
pc.lockDesktop();
````
The lockDesktop function looks like the following. It uses the System.Runtime.InteropServices. 
````
[DllImport("user32")]
public static extern void LockWorkStation();

public void lockDesktop()
{
    LockWorkStation();
}
````
5. To shutdown Desktop,call the function shutdownDesktop.
````
public void shutDownDesktop()
{
     System.Diagnostics.Process.Start("shutdown", "/s /t 0");
}
````
Here the "/s" parameter means shutdown & "/t 0" means after 0 second time has passed.

6. To restart Desktop,call the function restartDesktop.
````
public void restartDesktop()
{
    System.Diagnostics.Process.Start("shutdown", "/r /t 0");
}
````
Here, "/r" means restart & "/t 0" states after 0 second time has passed.