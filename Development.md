## Setup
Prerequisites 
* Java 1.8+
* Eclipse 4.3 or newer
* GWT 2.7+ (Eclipse plug-in and SDK) [installation instruction](http://www.gwtproject.org/usingeclipse.html)
* node.js 0.10.30 or newer ```# yum install nodejs.x86_64```
* npm 2.1.4 or newer ```# yum install npm``` then ```# npm install -g npm ```
* bower 1.3.9 or newer ```# npm install -g bower```
* (optional) gulp 3.8.8 or newer ```# npm install --global gulp```

Checkout the AutonCMDSWebGUI project in the Eclipse from the Auton SVN repository at
``` svn://svnhub.int.autonlab.org/psycho/auton/AutonCMDSWebGUI/trunk ```

Install dependencies. Assuming the project directory is ```~/workspace/AutonCMDSWebGUI```, do
```
$ cd ~/workspace/AutonCMDSWebGUI/war
$ bower install # install all dependencies into cmds/bower_components
```

## Launch cmds.js
In eclipse, right click on the file ```AutonCMDSWebGUI_HTTPS.launch``` to load cmds.js in HTTPS, or ```AutonCMDSWebGUI.launch``` in HTTP.
Then point your browser to an individual widget, e.g.
```
https://127.0.0.1:8888/index.html#/carousel
or
http://127.0.0.1:8888/index.html#/carousel
```
You can find a list of available widgets in ```app.js```.

This only allows you to access an individual widget. To perform massive screening and other computation operations, you need to run cmds.js in OWF as described in the next section.

## Launch cmds.js in OWF
This section describes loading the full stack of CMDS widgets in OWF.

### Install OWF
Download the package containing version 7.0.1 from http://www.ozoneplatform.org/download.html. We'll install it at ```~/apps/owf```. Create the directory if it doesn't exist already. Extract the content of the owf zip file and place them there.
### Start OWF
To launch OWF, do
```
~/apps/owf/apache-tomcat-7.0.21/bin/startup.sh
```
It opens port 8443(https) and 8080(http). We use https.

Point your browser to ```https://localhost:8443/owf```. You can use this sample account to log in.
```
testAdmin1
password
```
### Shutdown OWF
To shutdown OWF, do
```
~/apps/owf/apache-tomcat-7.0.21/bin/shutdown.sh
```
### Install CMDS widgets
Start the cmds.js with https in Eclipse.

Log into OWF as admin.

Now we import the dashboard widget. 
* Follow the instruction in section 1 at [Creating Widgets](https://github.com/ozoneplatform/owf/wiki/OWF-7-Administrator-Creating-and-Editing-Widgets).
* Use the descriptor URL ```https://localhost:8888/cmds/dataset-carousel/descriptor/descriptor-localhost.html```
* Grant the widget access to testAdmin1 by **Users -> Add -> testAdmin1 -> OK**
* Finally, open the widget by clicking the widget in the launch menu.

Repeat the above steps for the other widgets. Available widgets are

Widget | Descriptor URL
--- | ---
Dashboard | ```https://localhost:8888/cmds/dataset-carousel/descriptor/descriptor-localhost.html```
Massive screening | ```https://localhost:8888/cmds/massive-screening/descriptor/descriptor-localhost.html```
Lift screening | ```https://localhost:8888/cmds/lift-screening/descriptor/descriptor-localhost.html```
Pivot table | ```https://localhost:8888/cmds/pivot/descriptor/descriptor-localhost.html```
Analysis | ```https://localhost:8888/cmds/analysis/descriptor/descriptor-localhost.html```

### Troubleshooting
1. Both OWF https and cmds.js https are self signed and run on localhost, so accept the browser security warning to proceed.
2. You may encounter an issue where imported CMDS widgets are inaccessable (e.g. icons doesn't show in OWF). This is because OWF (port 8443) and cmds.js (port 8888) run on different ports, and you'll need to accept the security risk for both. To resolve this, open a new tab and type in any cmds.js URL, such as ```https://127.0.0.1:8888/cmds/img/icon-640.png```.

## Compilation
Install [gulp](#setup). Run the build script.
```
$ cd ~/workspace/AutonCMDSWebGUI
$ ./build.sh
```
This creates cmds.war ready to be deployed in Tomcat.

## Deployment
Copy the cmds.war to ~/apps/owf/apache-tomcat-7.0.21/webapps/. And fire up the Tomcat if it's not running already.

Then install CMDS widgets in the same way described in [Install CMDS widgets]() with the following descriptor URLs.

Widget | Descriptor URL
--- | ---
Dashboard | ```https://localhost:8443/cmds/cmds/dataset-carousel/descriptor/descriptor.html```
Massive screening | ```https://localhost:8443/cmds/cmds/massive-screening/descriptor/descriptor.html```
Lift screening | ```https://localhost:8443/cmds/cmds/lift-screening/descriptor/descriptor.html```
Pivot table | ```https://localhost:8443/cmds/cmds/pivot/descriptor/descriptor.html```
Analysis | ```https://localhost:8443/cmds/cmds/analysis/descriptor/descriptor.html```