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
