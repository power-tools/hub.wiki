To understand how TypeScript Generator works I offer up a crash course. It is assumed that you are familiar with the learning links prior to starting this and that you enjoy large walls of text.

## How to Build

1. First thing you will want to do is fork the PowerTools Hub to your own repository. You will need your own GitHub account to do this. Here's what it looks like when you've forked: [[/images/tsgbuild1.png]]

2. Now let's ensure you have some pre-requisites installed:
   - VSCode or a similar lightweight nodejs centric editor (but let's be real VSCode is awesome)
   - NodeJS
   - git bash
3. Now, clone the repo to your desktop by hitting the clone button on the forked repo. I like to do it this way:

[[/images/tsgbuild2.gif]]

4. For the purposes of this course I will add a remote to the original repo so I can add in a few enhancements. Follow the contribute to someone's repository guide to figure that part out. Regardless, enter `cd hub` followed by `code .` to save time and bring your self into the IDE.
5. Open up the terminal in VSCode and enter `cd typescript-generator` followed by `npm install`. This will build out all the necessary bits to build the application on your desktop.

6. Type in `yarn build` into the terminal. When this completes you should notice a build folder has been created. That has all the necessary files to render TypeScript Generator in a Dynamics 365 instance without PowerTools.

Through this effort we've used several technologies. We used GitHub to fork a repo. We used command line because we're grown-ups :grin: We used git bash to clone that repo to our desktop and add remotes. We used VSCode as our IDE. Then we used node package manager, which is packaged with NodeJS, to flesh out our node_modules folder based on package.json. Then we used yarn, an improvement to npm in some eyes, to give us an easier to type build command (the npm equivalent would have been `npm run build`). That build command leveraged webpack, webpack plugins, babel, and tons of other voodoo to build minified and tree-shaken production files that turn our fancy React project into something that renders and can be debugged in Dynamics 365. Neat.

## How to Deploy

1. In the build folder open up `index.html`. Optionally, install the Prettier extension for VSCode and use it to format the html that was built. It'll look like this if you formatted it or else all on one line: [[/images/tsgdeploy1.png]]
2. Webpack created our index.html file for us but I haven't found out yet how to change how it builds the relative paths. For now, lets manually remove the first "/" from the `link href` and `script src` otherwise this will not render in Dynamics.
3. You can now use your favorite web resource manager (or manual upload) to deploy `build/index.html`, `build/static/js/main.js`, and `build/static/css/main.[hashcode].css`. The only thing you need to be careful of is relative paths. Make sure that when the files are uploaded that they follow a format similar to:
   - `pt_/typescript-generator/static/js/main.js`
   - `pt_/typescript-generator/index.html`
   - `pt_/typescript-generator/static/css/main.[hashcode].css`

In this section, the main hang-ups lie in the manual intervention currently involved in modifying the html and ensuring proper relative paths. I don't anticipate these to be long-term issues **I've fixed this with the latest power tools create react app and plan to backfill so this solution is built using it**.

## How the TypeScript Definition Files are Generated.. and why you might care

Let's start in reverse order and address why you as a Dynamics 365 Customizer may care about TypeScript Definition files in a general sense and also specifically regarding this solution. If you open up package.json in the typescript-generator folder you will notice under dev dependencies that we have a line for `@types/xrm`. I installed this package using npm in order to aide me in the development of TypeScript Generator. Take a look at example use in `src/components/processOption.tsx`. On line 9 you'll see the following

```TypeScript
const url = parent.Xrm.Page.context.getClientUrl();
```

Take a moment to hover over the words url and getClientUrl(). That context you are receiving regarding the method and it's return object is a result of having a TypeScript Defintion file for the Xrm object using `@types/xrm`. Now delete `.Page.context.getClientUrl();` and type "." You'll now see intellisense of all the methods and properties associated with the Xrm object and get typeahead functionality as well. This is another benefit of using TypeScript Definition Files.

This is the generic use case, one that spans across all implementations of Dynamics 365. But what about having this functionality specific to the schema of your Dynamics 365 instance? That's where TypeScript Generator comes in. Now that you have TypeScript Generator locked and loaded in a Dynamics 365 Instance I'd like for you to use it and download a definition file for the Contact Entity. Bring that downloaded file into the root of the typescript-generator folder. Now put a few carriage returns in any of the `.tsx` files and type the following:

```TypeScript
const c: IContact = {

}
```

Now type the letter 'f' inside the curly braces. You should be seeing all the schema names of the attributes of contact that start with the letter f along with their types. This helps save a lot of time as developers don't need to go back and double check schema names in the system or verify their typing. With typeahead functionality it also makes it so developers can't make easy mistakes involving capitilization, spelling, or not being an existant field.

Alright so that's the value proposition. Keep in mind that TypeScript Generator is still in it's infancy and does not yet match the functionality of the XrmToolbox version. It will soon though. Let's now learn how these definition files are being generated. Now would be a great time for you to circle back on Scott Durow's Killer TypeScript guide as we will be using it to step through some code. If you don't have it already, install Fiddler and configure it so that you have two rules like what were in that learning link except the regex is modified to match the relative path of the main.js file you deployed. If all went according to plan you should see this when you open Chrome Dev Tools against TypeScript Generator in your browser:

[[/images/tsgdebug1.png]]

Now put breakpoints in the following places and step through the code by hitting f5 and then f8 (it will provide you more context than I could adequately write):

```
--static
    --js
        --components
            App.tsx
                line 14
                line 22
                line 23
            useOptions.tsx
                line 8
                line 12
                line 19
                line 28
            processOption.tsx
                line 10
                line 17
                line 25
                line 51 + 52
```

Along the way make sure to be hovering over and adding watches so you can see more context on the objects being used. Some of these breakpoint hit onLoad and some of them require you to select an entity(s) and click "Generate"

## How To Enhance TypeScript Generator

Through the process of walking through this course I've noticed some undesirable issues with the PowerTool that I'd like to fix. I'm going to walk through that here to show how the PowerTools enhancement path works currently. ****Note: You need to have the latest PowerTools Solution installed on the CRM Org you're working in so that you can package enhancements into it.**

First, I am going to go in and update the GitHub repository link that shows in the upper right-hand corner of TypeScript Generator as it is out of date. To do that I go into `src/components/header/header.tsx` on line 12 and change the href to https://github.com/power-tools/hub.  I can then check my work by saving and then typing ```yarn build``` in the terminal.  Since I have Fiddler listening to my build folder a simple refresh in the browser shows the modified link.

The next thing I noticed was that if I picked an entity that consisted of multiple words then the interface in the d.ts file was broken due to needing to be one word.  To fix this I added the following to processOption.tsx line 18.

```TypeScript
const selectedEntityNoSpaces = selectedEntity.text.replace(/ +/g, "");
```

And then modified line 53+54 to selectedEntityNoSpaces

```JavaScript
tsoutput = tsoutput.replace('RootObject', `I${selectedEntityNoSpaces}`);
fileDownload(tsoutput, `${selectedEntityNoSpaces}.d.ts`);
```

After a build and a refresh the issue is resolved.  Finally, I noticed that earlier when I created a contact entity using a downloaded d.ts file as part of this course that VSCode stated that it was missing required fields.  In TypeScript, if a property of an interface doesnt have a ```?``` after it then it is assumed to be a required field. And you cannot build if you instantiate an object that doesn't have all of it's required fields.  The compiler will catch and throw an error. To solve this I will do the following:

```JavaScript
// line 10 of processOption.tsx I added the required field metadata to the retrieval
fetch(
    `${url}/api/data/v9.0/EntityDefinitions(${
        selectedEntity.key
    })/Attributes?$select=LogicalName,AttributeType,IsRequiredForForm`
)

// line 20 of processOption.tsx I go through and add the ? if it's not required
attributes.forEach((attr) => {
    if (!attr.IsRequiredForForm){
        attr.LogicalName += "?";
    }
})

// line 60 of processOption.tsx I strip out all undesired single quotes that are being added for reasons I'm not entirely sure of
tsoutput = tsoutput.replace(/'/g,'');

// and in src/models/attributemetadata.ts I made an update to handle the retrieval of IsRequiredForForm
export interface IAttributeMetadata {
    AttributeOf: string;
    AttributeType: string;
    LogicalName: string;
    MetadataId: string;
    IsRequiredForForm: boolean;
}
```

After saving and building my changes and refreshing the browser everything looks great as fiddler injects my changes and the output file now has ? marks for unrequired fields and doesn't for required fields.  Next I verify my changes can deploy and package up my solution by replacing main.js in Dynamics 365 with the latest from my build folder.  After publishing customizations, turning off fiddler, and refreshing the browser I verified that all my changes work on deploy.

We're in the home stretch now.  I export the latest solution and add it to the forked repository on my local machine. In the root where the other unmanaged solution lives.  I follow the contribute to other's repository learning link from here on out to push the changes to my personal repo and then request a pull request back into power-tools/hub master branch. And then I accepted the pull request as the owner and merged the changes. You can see it all here: <https://github.com/power-tools/hub/pull/2/files>

If you've made it this far great job :clap:  That was a a real gauntlet to document out so I can only imagine how difficult it was to follow.  You're now ready to make your own PowerTools solutions.