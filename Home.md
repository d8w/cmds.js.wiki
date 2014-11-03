## Accessing the demo site
The cmds.js demo site is only available inside the Auton lab.

Two steps
1. create an ssh tunnel between your desktop and the demo site server
2. point your browser to ```https://localhost:8443/owf```
```
testAdmin1
password
```

## Creating ssh tunnel
### Linux/Mac
```
ssh -L8443:localhost:8443 <your_auton_account>@compute-0-0.int.autonlab.org
```
### Windows
Download PuTTY.exe from [http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe](http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)
