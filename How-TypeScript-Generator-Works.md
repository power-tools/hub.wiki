under construction 👷 

To understand how TypeScript Generator works I offer up a crash course. It is assumed that you are familiar with the learning links prior to starting this.

## How to Build

1. First thing you will want to do is fork the PowerTools Hub to your own repository.  You will need your own GitHub account to do this. Here's what it looks like when you've forked: [[/images/tsgbuild1.png]]

2. Now let's ensure you have some pre-requisites installed:
   * VSCode or a similar lightweight nodejs centric editor (but let's be real VSCode is awesome)
   * NodeJS
   * git bash
3. Now, clone the repo to your desktop by hitting the clone button on the forked repo.  I like to do it this way:

[[/images/tsgbuild2.gif]]

4. For the purposes of this course I will add a remote to the original repo so I can add in a few enhancements.  Follow the contribute to someone's repository guide to figure that part out.  Regardless, enter ```cd hub``` followed by  ```code .``` to save time and bring your self into the IDE.
      
5. Open up the terminal in VSCode and enter ```cd typescript-generator``` followed by ```npm install```.  This will build out all the necessary bits to build the application on your desktop.

6. Type in ```yarn build``` into the terminal.  When this completes you should notice a build folder has been created.  That has all the necessary files to render TypeScript Generator in a Dynamics 365 instance without PowerTools.

Through this effort we've used several technologies.  We used GitHub to fork a repo.  We used command line because we're grown-ups :grin: We used git bash to clone that repo to our desktop and add remotes.  We used VSCode as our IDE.  Then we used node package manager, which is packaged with NodeJS, to flesh out our node_modules folder based on package.json. Then we used yarn, an improvement to npm in some eyes, to give us an easier to type build command (the npm equivalent would have been ```npm run build```).

## How to Deploy

1. In the build folder open up ```index.html```.  Optionally, install the Prettier extension for VSCode and use it to format the html that was built.  It'll look like this if you formatted it or else all on one line: [[/image/tsgdeploy1.png]]
2. Webpack created our index.html files for us but I haven't found out yet how to change how it builds the relative paths.  For now, lets manually remove the first "/" from the ```link href``` and ```script src``` otherwise this will not render in Dynamics.
3. You can now use your favorite web resource manager (or manual upload) to deploy ```build/index.html```, ```build/static/js/main.js```, and ```build/static/css/main.[hashcode].css```.  The only thing you need to be careful of is relative paths.  Make sure that when the files are uploaded that they follow a format similar to:
    *  ```pt_/typescript-generator/static/js/main.js``` 
    * ```pt_/typescript-generator/index.html```
    * ```pt_/typescript-generator/static/css/main.[hashcode].css```

In this section, the main hang-ups lie in the manual intervention currently involved in modifying the html and ensuring proper relative paths.  I don't anticipate these to be long-term issues.

## How it generates Typescript Definition Files.. And why TypeScript Definition files Matter

