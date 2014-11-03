## Accessing the demo website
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

![screen shot 2014-11-03 at 4 12 10 pm](https://cloud.githubusercontent.com/assets/9220766/4890346/2f39290e-639e-11e4-9726-cc8292e14bfd.png)
![screen shot 2014-11-03 at 3 50 45 pm](https://cloud.githubusercontent.com/assets/9220766/4890347/2f3a1c74-639e-11e4-92d0-82d702374555.png)