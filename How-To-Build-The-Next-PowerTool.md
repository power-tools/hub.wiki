# The Next PowerTools Solution

Honestly, I'm not sure what the next community-built PowerTools solution will look like. I also don't want dictate how people go about their creative process as I feel that could have an impact on the quality of solutions the community comes up with.  That being said, I do have a few ideas and observations I'd like to share

## Discord

I think that GitHub is an amazing tool for collaborating with others on source code and documentation.  However, I think it may have some gaps in regards to realtime collaboration with others. Because of this, I have created a discord channel <https://discord.gg/HvkM6dG>.  Come on by and check it out.

## Cool New Developments

Not in any particular order here are some things that could make the next PowerTools Solution great:

* [PowerTools Components](https://www.npmjs.com/package/pt-components) - PowerTools now has an npm package for commonly used components. It can be added to a solution via ``` yarn add pt-components```
* [PowerTools Create React App](https://www.npmjs.com/package/pt-react-scripts) - I recently learned how to fork and publish my own version of create-react-app and this is the result of my labors.  It produces a create react app TypeScript template that removes several unnecessary components, forms the index.html better, and adds some PowerTools branding into the mix amongst other things.  I used it to create the richtext-editor and will use it moving forward on component and solution building.  Make sure you use yarn to generate it or else you will probably run into issues.

* [markdown-to-jsx](https://github.com/probablyup/markdown-to-jsx) - I might take this on if noone else does.  The idea would be to use this to create react components on top of markdown stored in a custom entity in Dynamics 365.  You could then tie it to Dynamics OOTB Training functionality to bring up rich documentation for different customizations and configurations you've built for a customer during the course of project. The training materials could then be updated easily by non-technical resources
    * An update on this front. PowerTools Components are a new feature and a rich text editor has been built as a component.  This component will be used (probably with other new components) to build out this PowerTool concept
