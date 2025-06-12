# Background and purpose
While railway tracks are geographical features "in the landscape", the geometry of which can be described with usual GIS data (coordinates and their reference systems) and conventions (defining "track centerline" for instance), railway vehicles are guided and in most cases except derailments, the linear coordinates of vehicles along a certain path fully characterizes their position, as well as most safety-critical parameters (such as distance to End of Movement Authority). Obviously, other spatial distances play important roles, such as lateral position of a vehicle with respect to a platform edge, or vertical distance between the locomotive roof and the contact wire. Here we limit the discussion to linear coordinates along the travel path.

IFC 4.1 and further versions include IfcAlignment and other EXPRESS types closely following and explicitly referencing ISO_19148 [<super>[Iso01]</super>](#Iso01). In particular, the definition of [IfcAlignment](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcAlignment.htm) results from joint efforts of (inter alia) six railway infrastructure managers in order to represent railway track geometries in the usual, parametric way, by defining a horizontal alignment, a vertical alignment, and a cant alignment, the conjunction of which results in the design geometry of a track centerline and of track rails.

It is therefore advisable to use IfcAlignment "as is", in conjunction with other, previously available IFC types relative to linear referencing. Consistency with concepts and data arising from other parts of the CDM is necessary: in particular, GeoSPARQL (used by sRSM, ERA Vocabulary and others) must be considered.

# Alternatives




# References
<a id="Iso01"></a>[Iso01]: [ISO 19148:2021, "Geographic information — Linear referencing"](https://www.iso.org/standard/75105.html)
