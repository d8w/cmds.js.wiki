## Accessing the demo website
Two steps:

1. forward port 8443
1. point your browser to ```https://localhost:8443/owf``` and log in with the following credential
```
testAdmin1
password
```
Accept the browser security warnings.

## Forwarding port 8443
### Linux/Mac
```
ssh -L8443:compute-0-0.int.autonlab.org:8443 <your_auton_account>@lop1.autonlab.org
```
### Windows
Download PuTTY.exe from [http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe](http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)

![screen shot 2014-11-03 at 4 12 10 pm](https://cloud.githubusercontent.com/assets/9220766/4890346/2f39290e-639e-11e4-9726-cc8292e14bfd.png)
![screen shot 2014-11-03 at 3 50 45 pm](https://cloud.githubusercontent.com/assets/9220766/4890347/2f3a1c74-639e-11e4-92d0-82d702374555.png)

## How to file a bug

1. Go to our **[issue tracker on GitHub](https://github.com/d8w/cmds.js/issues)**
2. Search for existing issues using the search field at the top of the page
3. File a new issue _including the info listed below_
4. Thanks a ton for helping make Brackets higher quality!

_**When filing a new bug, please include:**_

* **Descriptive title** - use keywords so others can find your bug (avoiding duplicates)
* **Steps** to trigger the problem that are specific, and repeatable
* **What happens** when you follow the steps, and **what you expected to happen** instead.<br>Include the exact text of any error messages if applicable (or upload screenshots).
* **OS version**
* **Browser and its version**
* **cmds.js version** located at the bottom of the dashboard widget, e.g. v0.1.8490
* **Any errors logged** in _Debug > Show Developer Tools_ - Console view

## Requesting a feature
File new feature requests as an issue, just like a bug.

1. Go to our **[issue tracker on GitHub](https://github.com/d8w/cmds.js/issues)**
1. Search for existing requests using the search field at the top of the page to see if it's already there.
1. File a new feature request _with the label **feature request**_