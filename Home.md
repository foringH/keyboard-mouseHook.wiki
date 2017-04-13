# How to use KeyboardMouseControl:

1.Open a WPF or Windows Form Application project.<br>
2.Add the KeyboardMouseControl class file to the project.<br>
3.Add mousekeyboardactivitymonitor.dll reference to the project. If it’s not available, please download it from [here]( http://api.256file.com/mousekeyboardactivitymonitor.dll/en-download-21063.html ) .<br>
4.	Make an instance of the KeyboardMouseControll class.The keyboard & mouse hook is initialized in the constructor. The mouseFlag & keyFlag are both set to 0 to enable it. For the value 1 both are disabled.
````
KeyboardMouseControl keyMouse = new KeyboardMouseControl();
````  
5.	To disable keyboard call the function keyDisable & to disable mouse call the function mouseDisable on the created instance.
````
keyMouse.keyDisable();
keyMouse.mouseDisable();
````
The methods are as following:
````
public void keyDisable()
{
    keyFlag = 1;

    Console.WriteLine("disabling keyboard");

}

public void mouseDisable()
{
       mouseFlag = 1;

       Console.WriteLine("disabling mouse");

}
````
6.	To enable the keyboard call the function keyEnable & to enable the mouse call the function mouseEnable on the created instance of KeyboardMouseControl class.
````
keyMouse.keyEnable();
keyMouse.mouseEnable();
````
The methods are written below:
````
public void keyEnable()
{
    keyFlag = 0;

    Console.WriteLine("enabling key");
           
}

public void mouseEnable()
{
       	mouseFlag = 0;

      	Console.WriteLine("enabling mouse");
            
}
````