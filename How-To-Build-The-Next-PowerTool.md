# The Next PowerTools Solution

Honestly, I'm not sure what the next PowerTools solution will look like. I also don't want dictate how people go about their creative process as I feel that could have an impact on the quality of solutions the community comes up with.  That being said, I do have a few ideas and observations I'd like to share

## Discord

I think that GitHub is an amazing tool for collaborating with others on source code and documentation.  However, I think it may have some gaps in regards to realtime collaboration with others. Because of this, I have created a discord channel <https://discord.gg/HvkM6dG>.  Come on by and check it out.

## Cool New Developments

Not in any particular order here are some things that could make the next PowerTools Solution great:

* [preact-compat](https://github.com/developit/preact-compat) - A compatibility layer that makes Preact, a really lightweight version of React, play nice with all the other modern tooling out there. A PowerTools Solution built on this would have a much smaller file size when built which would be great for large Dynamics 365 orgs and also helps as PowerTools grows in size.

* [markdown-to-jsx](https://github.com/probablyup/markdown-to-jsx) - I might take this on if noone else does.  The idea would be to use this to create react components on top of markdown stored in a custom entity in Dynamics 365.  You could then tie it to Dynamics OOTB Training functionality to bring up rich documentation for different customizations and configurations you've built for a customer during the course of project. The training materials could then be updated easily by non-technical resources

* [create-react-app --typescript](https://facebook.github.io/create-react-app/docs/adding-typescript) - So I gave this a go the other day and I found that there have been improvements made in several areas, HOWEVER, it also results in a lot more bundles and file dependencies.  I am not yet sure how that plays into the easy deployment model that is currently in place for PowerTools.  The silver lining here is that create-react-app can be modified for our needs by following this blog post: <https://auth0.com/blog/how-to-configure-create-react-app/>.  This method is considered more ideal than what I did for TypeScript Generator, ```npm run eject```.

