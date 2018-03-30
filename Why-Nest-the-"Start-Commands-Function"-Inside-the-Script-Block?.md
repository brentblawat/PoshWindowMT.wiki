Powershell.exe accepts multiple parameters that can be leveraged to launch the PowerShell Window. The -command parameter allows you to pass in commands that will be executed when the PowerShell Window launches. The -command parameter parses multiple arguments as sequential code. In doing this, you can run one set of code , then run another set of code, and so on. This means that if you try to use a parameter block in the beginning of the script block, it will not actually catch any of the serialized inputs because the next "argument", or input is run after the whole script block is placed into memory. This restricts the ability to pass information into the script block for processing, like a store number, system name, or an array of data.


While some may choose to go the .NET serialization route, a much simpler way is to nest a function, or another script block inside the outer script block 


When you leverage the start-process CMDlet with PowerShell.exe, you will need to leverage several arguments in the -ArgumentList section of the code. You'll see that we use "-Command"

$scriptblock = {
    # Since start-processes serializes the inputs, we have to create a function to accept the incoming parameter.
    # This is to work around the serialization.
    function Start-Commands ($system){

   }
}

Start-Process powershell.exe -ArgumentList '-Command',$scriptblock,"start-commands('$system')"



