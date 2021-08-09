This page should house the ideas and comments considered but mostly not implemented in the code base. 
The benefit of having his page is to capture the reasons behind not doing something. 
The notes here should be similar to issues, where a modification is prosed. 
In addition an argument why it was not implemented must be provided. 

# Granular core interfaces/classes for model 
*2021.08.09*:
As of now we have tree-like structure for base classes in data-psm, but similar is in pim model. 
Instead we may define three separate types (human readable, interpretable and technical) and provide way to detect those types.
In order to make this work we would need to change the interfaces to classes, to implement the type detection. 

The disadvantage is that by assigning methods to the model objects we can not use ```as``` methods to simply cast the resources. 
This can be an issue as a single resource may have multiple types when loaded from RDF. 
Should we decide that each resource, IRI, can be of only one type, we may decide to convert the code to classes.
