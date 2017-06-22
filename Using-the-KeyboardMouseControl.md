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
6.	To enable the keyboard call the function keyEnable & to enable the mouse call the function mouseEnable on the created instance of KeyboardMouseControl class.
````
keyMouse.keyEnable();
keyMouse.mouseEnable();
````
7. All the key events are suppressed in HookManager_KeyDown & HookManager_KeyUp, setting the value of ( KeyEventArgs e ) e.SuppressKeyPress to ‘true’. So the Key press events are not passed to the system to process it, rather it says to the system that the key press has been handled.
````
private void HookManager_KeyDown(object sender, KeyEventArgs e)
{
    Console.WriteLine(e.KeyData.ToString() + " Pressed");
 
    if (e.KeyCode==Keys.Escape && escDown==false)
    {
        escDown = true;

        Console.WriteLine("PUSHING in ESC:Value:"+escDown);
                
    }

    if (e.KeyCode == Keys.G && escDown==true)
    {
         Console.WriteLine("PRESSED G while ESC is down");

         keyEnable();
         mouseEnable();
                        
     }
           
     if (keyFlag == 1)
     {
         e.SuppressKeyPress = true;
     }
}

private void HookManager_KeyUp(object sender, KeyEventArgs e)
{
    Console.WriteLine(e.KeyData.ToString() + " Released");

    if (e.KeyCode == Keys.Escape && escDown==true)
            {                
                escDown = false;
                Console.WriteLine("Poping ESC:Value:"+escDown);
            }

            
            if (keyFlag == 1)
            {
                e.SuppressKeyPress = true;
            }
}
````

8. All the mouse click events are also suppressed in HookManage_MouseDown method. The mouse click event ( MouseEventExtArgs e) e.Handled is set to ‘true’. So the mouse click event is not passed to the System rather it says to the system that the event has been handled. 
````
private void HookManager_MouseDown(object sender, MouseEventExtArgs e)
{
    Console.WriteLine(e.Button.ToString() + " Pressed");      
    e.Handled = true;
}
````
9. The ‘Esc+G’ key is used to enable both the mouse & keyboard in case you disable both in HookManager_KeyUp & HookManager_KeyDown method. So it enables both the keyboard & the mouse.<br> 