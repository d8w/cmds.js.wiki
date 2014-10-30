## Setup
Prerequisites 
* Eclipse 4.3 or newer
* GWT 2.5 or newer (Eclipse plug-in and SDK) [installation instruction](http://www.gwtproject.org/usingeclipse.html)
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

## Launch cmds.js in OWF
## Compilation
## Deployment