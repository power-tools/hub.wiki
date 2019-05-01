# What are Flow Triggers

A flow trigger is a custom entity that consists of a simple key value pairing as such:

[[/images/flowtrigger1.png]]

Having this structure enables you to fire Microsoft Flow on demand from Dynamics365 automagically, which as of writing this is not yet an available feature. I implemented this flow to handle the triggers:

[[/images/flowtrigger2.png]]

This idea is not new, I took it from another blog I can't find at the moment.  I did add slightly to the concept through the use of a switch and utilzing values.  It was originally thought as a way to handle onchange of specific fields but that now seems to be getting handled by Power Apps Flow Custom CDS Connectors. 