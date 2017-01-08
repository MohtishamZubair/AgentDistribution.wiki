Currently lots of articles are available on net. But none able to enable single setup to work on Angular2 + typescript in VS2015 community (Update 3). You've to run npm install & also npm start commands on command line to run the project and enable auto compile, as these commands do start Node.JS server (which is not required in VS2015) and also auto compiling option for typescript changes. Mean while your mvc based application is also not compile-able or build-able. In following walk through you will be able successfully work on Angular2 without need to run above mention commands just run application in debugging mode (F5) or without it (Ctrl + F5) and your changes of Typescript files will be there in browser refresh and also MVC application build will be successful. Let's start it by following steps

- Install Typescript
- Install Node.Js & Npm
- Setup for Angular 2

## Install Typescript

You need to first of all install Typescript, Node.js + npm (node package manager)

For Type Script you can install it from VS2015(Update 3)

Tools > Extensions ... 

![select extension from tools](https://github.com/MohtishamZubair/AgentDistribution/blob/master/src/wiki/SetNugetPackage.png)

then on open dialog select **online** option like ![select on line ](https://github.com/MohtishamZubair/AgentDistribution/blob/master/src/wiki/ExtensionsPackages2Online.png)

then type search box for typescript and in results latest typescript on this date 8 jan'17 it was TS version 2.0.6

![select on lastest TS ](https://github.com/MohtishamZubair/AgentDistribution/blob/master/src/wiki/ExtensionsPackages3Online.png)
Then select download and follow screen to install as screen guide you

![select on download TS ](https://github.com/MohtishamZubair/AgentDistribution/blob/master/src/wiki/ExtensionsPackages4Online.png)


After successful installation restart the Visual Studio. Now on Typescript will be enable in all projects. If you don't want to install it via VS2015 then you can go to Typescript site and install it from installer as well.

https://www.microsoft.com/en-us/download/details.aspx?id=48593

## Installing Node.js + npm

After that install Node.js + npm from [their site](https://nodejs.org/en/download/), in fact no need of node.js server as visual studio has its own debugging express server, however VS2015 needs npm to resolve dependencies mention in package.json file. Make sure you should be able to run node and npm commands from anywhere in  your system via command line i.e. node and npm exe should be added to your path variables. Plz follow instructions from their site carefully. 

Now you are all most ready for angular 2 setup in VS.

### Test typescript simple project in MVC 5 Web Application

Then follow this tutorial mentioned in link [Typescript installation test in VS2015](https://github.com/Microsoft/TypeScript-Handbook/blob/master/pages/tutorials/ASP.NET%204.md) on typescript github repository to check things are working for Typescript. In fact this repository also contains action namely typescriptset in home controller, which is extracted from this same link. Don't follow complete article only for typescript is running well. And stop following when you reach **Add Angular 2**

[Typescript installation test in VS2015](https://github.com/Microsoft/TypeScript-Handbook/blob/master/pages/tutorials/ASP.NET%204.md)

And when you reached successfully to 

**Add Angular 2**

Then stop following article 

##  Setup for Angular 2

Then simple performs following steps to work with AngularJS 2 

Now what you need to do is simply copy zip from 

[angular setup zip](https://github.com/MohtishamZubair/AgentDistribution/blob/master/AngularVS2015Setup/vs2015Angularjs2setup8jan0136PST.zip). This zip is prepared for VS2015 Community for making changes in package.json & tsconfig.json from [angularjs2 github repository](https://github.com/angular/quickstart)

And unzip it on root of your project. Then include these folders and files in your project by right click on project name and select "include in project" option.

1. package.json ( contains dependencies and required angular2 modules along with their version, extracted from Angular2 repository)
2. systemjs.config.js
3. app [folder] containing two ts files

Mean while two files under Views folder also changes i.e. _layouts.cshtml and index.cshtml

No need to include any other files or folders like "node_modules", it should be generated automatically. Now press F5 to run application in debugging mode.

 That's it. Now refresh the browser you should see this message

### angular2 has been set!

As angular2 has been setup now no need to build the project or run separate npm start or install command from command prompt

## Note
- Try to run all installation using administrator privileges and also the VS2015.
- Node_modules folder should be generated automatically based on package.json file on root.



