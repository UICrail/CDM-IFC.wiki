# Track alignment in IFC
The representation of track alignment (curves, slopes, cant variations) is an essential part of the IFC Rail project, and is now published as part of IFC 4.3 ADD2. It is a kind of "parametric geometry", where 3D curves in space are represented via their horizontal projection (IfcAlignmentHorizontal) and vertical projection (IfcAlignmentVertical). See the [IfcAlignment documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcAlignment.htm).

In addition, since railroad tracks (or roads...) are "ribbons" rather than infinitely thin lines in space, IfcCant will provide the corresponding "twist" information.

IfcAlignment is generalized by [IfcLinearPositioning](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcLinearPositioningElement.htm), an "entity describing positioning according to a curve". Under IfcLinearPositioning, there is no restriction to the description of such a curve, while IfcAlignment provides a wide but limited catalog of curve segments (line, circular arc, clothoid, etc.) for the user to assemble. IfcAlignment reflects current railway infrastructure design practice and gets the focus here, while the more general IfcLinearPositioning should not be ignored.

# Matching with other CDM elements

In railway infrastructure applications, linear entities (tracks, multitrack lines, tunnels...) are predominant. Tracks and lines composing a network are represented, in the CDM, by various aspects, such as:
* topology (reflecting the function "guiding rolling stock");
* geographic positioning (geometry with respect to the surface of the earth);
* geometry (for the purpose of track layout, kinematic analysis of circulating rolling stock on the track, or placement of infrastructure objects with respect to each other).

Currently, topology is illustrated by RSM with, essentially, linear elements. Geographic positioning is taken care of by GeoSPARQL. IFC4.3 ADD2 provides all necessary representations of railway track "alignment" (parametric geometry), in particular thanks to the contributions of the IFC Rail project. Moreover, using IfcAlignment ensures a smooth interfacing will all other BIM-related aspects of railway infrastructure description, which is why the LinX4Rail project included IFC4.3 in the CDM federation.

The proposed linking of IfcAlignment with other CDM model elements is further described in <insert link>.

# Geographic data representation in IFC
In IFC, (track) alignment is expressed by means of segments (horizontal, vertical, cant) in a cartesian coordinate system. In the present case, we chose the ETRS89-LCC Lambert Conformal Conic projection, following INSPIRE recommendations for pan-European, small scale application (less than 1:500,000).

Since version 4.3 ADD1, IFC introduced the entity (class) IfcWellKnownText; quoting from [the IFC documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcWellKnownText.htm): "A Well Known Text (WKT) literal is a structured textual representation of the definition of a coordinate reference systems according to ISO 19125-1:2004 or ISO 19162:2019." Still quoting from the same page, "This entity is not part of a standardized schema subset or implementation level", and it is not currently used for representing "polylines" (IFC term) composed of successive straight lines, i.e. "linestrings" in the sense of GeoSPARQL.

Works are ongoing (esp. under the IFC Tunnel workgroup), aiming at expanding the compatibility with OGC standards in view of IFC 4.4. [1]

# External References
[1] [The IFC-Tunnel project – Extending the IFC standard to enable high-quality exchange of tunnel information models](https://mediatum.ub.tum.de/doc/1701568/vlftpzch4qp85zeexl28daurb.2022_Borrmann_IFC-Tunnel_ICCCBE.pdf): provides background information regarding alignment and its usage.

