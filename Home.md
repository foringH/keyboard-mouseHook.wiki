# How to use KeyboardMouseControl:

i.	Open a WPF or Windows Form Application project.
ii.	Add the KeyboardMouseControl class file to the project.
iii.	Add “mousekeyboardactivitymonitor.dll” reference to the project. If it’s not available, please download it from [here](http://api.256file.com/mousekeyboardactivitymonitor.dll/en-download-21063.html) .
iv.	Make an instance of the KeyboardMouseControll class.The keyboard & mouse hook is initialized in the constructor. The mouseFlag & keyFlag are both set to 0 to enable it. For the value 1 both are disabled.
`KeyboardMouseControl keyMouse = new KeyboardMouseControl();`
v.	To disable keyboard call the function keyDisable & to disable mouse call the function mouseDisable on the created instance.
`keyMouse.keyDisable();
keyMouse.mouseDisable();
`
The methods are as following:
`public void keyDisable()
{
    keyFlag = 1;

    Console.WriteLine("disabling keyboard");

}

public void mouseDisable()
{
       mouseFlag = 1;

       Console.WriteLine("disabling mouse");

}
`
