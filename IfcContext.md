# Purpose

BIM information is exchanged in the context of an IfcProject that provides the context in which the information is to be understood. As indicated in [the IFC 4.3 ADD2 documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcProject.htm), 

> IfcProject establishes the context for information to be exchanged or shared, and it may represent a construction project but does not have to. The IfcProject's main purpose in an exchange structure is to provide the root instance and the context for all other information items included.

"May represent" invites to the definition of similar or broader concepts, corresponding to other such contexts as "Network Statement", "Short notice amendments to Network Statement annexes", "Register of infrastructure", etc.

IFC provides one sibling class (IfcProjectLibrary) and an abstract superclass (IfcContext).

# Proposed solution

Rather than altering the definition of IfcProject, we should define other relevant contexts and derive them from IfcContext or IfcProject, whatever is appropriate. These extensions should become part of the CDM-IFC adapter.

The adapter could also involve other ontologies such as PROV-O or CIDOC CRM, since we are talking here about "documentation": here, we are addressing concepts that are hardly related to the buildings or tracks domain, but are related to information management. CIDOC CRM was initially designed for usage in cultural heritage matters, but this should not be a deterrent.

_Please note that adapters may consider to define not only subclasses, but also equivalent classes or superclasses (e.g. links to higher level ontologies) when needed_.