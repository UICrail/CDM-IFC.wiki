# Track alignment in IFC
The representation of track alignment (curves, slopes, cant variations) is an essential part of the IFC Rail project, and is now published in IFC 4.3 ADD2. It is a kind of "parametric geometry", where 3D curves in space are represented via their horizontal projection (IfcAlignmentHorizontal) and vertical projection (IfcAlignmentVertical). See [the general IfcAlignment documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcAlignment.htm).

In addition, since railroad tracks (or roads...) are "ribbons" rather than infinitely thin lines in space, IfcCant will provide the corresponding "twist" information.

# Geometry (sampled) representation in IFC
IFC generally represents line geometries by a sequence of points. When the first and last point have the same coordinates, the line is closed into a loop. This representation is somewhat resource-intensive, as each point is an identified resource.

The strength of this representation is that the intervals between successive points need not be straight lines: they can also be curves with detailed characteristics - arcs of circle, transition curves... reflecting track engineering practice.

Since version 4.3 ADD1, IFC introduced the entity (class) IfcWellKnownText; quoting from [the IFC documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcWellKnownText.htm): "A Well Known Text (WKT) literal is a structured textual representation of the definition of a coordinate reference systems according to ISO 19125-1:2004 or ISO 19162:2019." Still quoting from the same page, "This entity is not part of a standardized schema subset or implementation level", and it is not currently used for representing "polylines" (IFC term) composed of successive straight lines, i.e. "linestrings" in the sense of GeoSPARQL.

Works are ongoing (esp. under the IFC Tunnel workgroup), aiming at expanding the compatibility with OGC standards in view of IFC 4.4. [1]

# External References
[1] [The IFC-Tunnel project – Extending the IFC standard to enable high-quality exchange of tunnel information models](https://mediatum.ub.tum.de/doc/1701568/vlftpzch4qp85zeexl28daurb.2022_Borrmann_IFC-Tunnel_ICCCBE.pdf): provides background information regarding alignment and its usage.

