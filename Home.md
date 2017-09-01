# ITUnI Development Guide

Framework for building ITUnI App Module: [Ionic Framework](http://ionicframework.com/)

## Get Started with Ionic
1. Install Ionic CLI:
```
npm install -g cordova ionic
```

2. Create Ionic project: `ionic start` will create an app from a template. You can list all templates with the `--list` option.
```
ionic start appName templateName
```

3. Run the application on browser: `ionic serve` will start local web development server, you can serve with `--lab ` option to see multiple platforms at once   
```
cd appName
ionic serve
```

## Cordova related command
* [ionic cordova platform](http://ionicframework.com/docs/cli/cordova/platform/): Manage Cordova Platform targets
```
ionic cordova platform [<action>] [<platform>]
```
* [ionic cordova plugin](http://ionicframework.com/docs/cli/cordova/plugin/): Manage Cordova plugins
```
ionic cordova plugin [<action>] [<plugin>]
```
* [ionic cordova build](http://ionicframework.com/docs/cli/cordova/build/): Build (prepare + compile) an Ionic project for a given platform
```
ionic cordova build [<platform>]
```