# Background and purpose
While railway tracks are geographical features "in the landscape", the geometry of which can be described with usual GIS data (coordinates and their reference systems) and conventions (defining "track centerline" for instance), railway vehicles are guided and in most cases except derailments, the linear coordinates of vehicles along a certain path fully characterizes their position, as well as most safety-critical parameters (such as distance to End of Movement Authority). Obviously, other spatial distances play important roles, such as lateral position of a vehicle with respect to a platform edge, or vertical distance between the locomotive roof and the contact wire. Here we limit the discussion to linear coordinates along the travel path.

IFC 4.1 and further versions include IfcAlignment and other EXPRESS types closely following and explicitly referencing ISO_19148 [<super>[Iso01]</super>](#Iso01). In particular, the definition of [IfcAlignment](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcAlignment.htm) results from joint efforts of (inter alia) six railway infrastructure managers in order to represent railway track geometries in the usual, parametric way, by defining a horizontal alignment, a vertical alignment, and a cant alignment, the conjunction of which results in the design geometry of a track centerline and of track rails.

It is therefore advisable to use IfcAlignment "as is", in conjunction with other, previously available IFC types relative to linear referencing. Consistency with concepts and data arising from other parts of the CDM is necessary: in particular, GeoSPARQL (used by sRSM, ERA Vocabulary and others) must be considered.

# Adapting IfcAlignment and GeoSPARQL
## Grassroots approach: considering the serialization of "linestrings" (WKT, GML) or "polylines" (IFC)
### Differences between WKT Linestring, GML Linestring, IFC Polyline
<img width="897" alt="image" src="https://github.com/user-attachments/assets/5a22aaf1-b9bd-423c-9b18-92e54e6e0df2" />


# Alternatives
Other implementations of ISO 19148, or parts thereof, have been examined.
* the former RTM/RSM positioning package included both coordinate reference systems (CRS) and linear referencing systems (LRS) descriptions. Since the CRS description migrated to GeoSPARQL via a minimal adapter, keeping only the LRS part was not appealing when IFC had to be adopted anyway.
* [DATEX](http://cef.uv.es/lodroadtran18/def/transporte/dtx_srti) is:

>> An RDF/OWL vocabulary to represent SRTI (= Safety-related traffic information) DATEX II profile (according the Commission Delegated Regulation (EU) No 886/2013) within the European LOD-RoadTran18 action "Supporting the cross-border use of Road Traffic Data with Linked Open Data based on DATEX II (LOD-RoadTran18)" (Agreement No: INEA/CEF/ICT/A2018/1803421, Action No: 2018-EU-IA-0088). The vocabulary is used for mapping between DATEX II vers. 3 and LOD formats.

DATEX II inter alia transposes parts of ISO 19148. Again, given the use of IFC, it did not seem useful to add this complex vocabulary for only using its ISO_19148-related parts.


# References
<a id="Iso01"></a>[Iso01]: [ISO 19148:2021, "Geographic information — Linear referencing"](https://www.iso.org/standard/75105.html)
