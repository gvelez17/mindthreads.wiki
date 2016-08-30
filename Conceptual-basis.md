##Mindthreads High Level

Users are not moving dots, but are rich structures with long term threads and connections to each other. 

Mindthreads attempts to model the relationship of the outside world to the inside world, by taking concrete things that exist in the world or digital world (ie text, images, links, video) and connect them to semantics that mean something to the user (mindmap)

To make it useful, we then have rules based on the semantics of what to do with them in the app; send them to other external apps, or implement internally to make things like to-do lists, diaries, blogs, visible category trees, discussion threads etc. 

The schema should be able to store triples such as:

    thing, relation, semantic (personal tag in my idea web)  
    thing, relation, thing  
    semantic, relation, semantic  

Things generally have URIs in the 'real' world of the web, or local storage, or some way of identifying the thing in the actual real world.
Semantic points' URI in 'personal' world may or may not be reachable by anyone else

Rules for what to do with the semantic points are probably expressed in code rather than another schema.

Semantic points may have category codes associated that pinpoint them in category trees that are public and/or user-defined.  They may also have tags and longer text associated to define them. They should have URIs in a user-defined space.

The MVP should have some of the apps implemented so that it does something useful immediately with the user's map.  This could be a diary-type blog and todo list.