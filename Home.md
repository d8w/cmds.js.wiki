## Accessing the demo website
The cmds.js demo website is only available inside the Auton lab network.

Two steps:

1. forward port 8443
1. point your browser to ```https://localhost:8443/owf``` and log in with the following account
```
testAdmin1
password
```
Proceed regardless of the security risk.

## Forwarding port 8443
### Linux/Mac
```
ssh -L8443:localhost:8443 <your_auton_account>@compute-0-0.int.autonlab.org
```
### Windows
Download PuTTY.exe from [http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe](http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)
