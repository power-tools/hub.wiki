* A publisher with the prefix of pt_
* The Powertools Sitemap: [[/images/ptstructure2new.png]]
* The PowerTools Modular App: [[/images/ptstructure3new.png]]
* The circular saw image that shows up as the app icon as well as the avatar in github and linkedin made by <a href="https://www.flaticon.com/authors/itim2101" title="itim2101">itim2101</a> from <a href="https://www.flaticon.com/"    title="Flaticon">www.flaticon.com</a> is licensed by <a href="http://creativecommons.org/licenses/by/3.0/" 			    title="Creative Commons BY 3.0" target="_blank">CC 3.0 BY</a>
* The TypeScript svg is pulled from TypeScript's GitHub page and used as the icon for Typescript Generator
* TypeScript Generator's index.html, used to pull in all other bundles using relative paths. (read more at [How TypeScript Generator Works](How-TypeScript-Generator-Works))
* The main css bundle for TypeScript Generator created by webpack
* The main js bundle for TypeScript Generator created by webpack
* **NEW** Flow Navigation Area & Flow Triggers - A custom entity used to trigger Microsoft Flows outside of the conventional CRUD method

As PowerTools grows, it is thought that this structure should handle most use cases.  New tools would be added as new subareas tied to their own webresources and other solution components.  Potentially, they would have their own Groups and Areas too.  Depending on the growth of PowerTools it may make sense at that point to split out the solutions into different Groups and Areas so users can choose how much of the PowerTools suite they have on their system.  Solutions can be built on top of what we have througout the community and don't necessarily need to be rolled into the master branch to be valuable.  With time we may also want to institute ways of controlling and verifying the integrity of our build and testcases as well.  Azure Pipelines and Jest would be prime candidates for this job.
