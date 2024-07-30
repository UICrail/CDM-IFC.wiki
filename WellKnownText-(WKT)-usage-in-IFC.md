# Situation
Since version 4.3 ADD1, IFC introduced the entity (class) IfcWellKnownText; quoting from [the IFC documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcWellKnownText.htm): "A Well Known Text (WKT) literal is a structured textual representation of the definition of a coordinate reference systems according to ISO 19125-1:2004 or ISO 19162:2019." Still quoting from the same page, "This entity is not part of a standardized schema subset or implementation level", and it is not currently used for representing "polylines" (IFC term) composed of successive straight lines, i.e. "linestrings" in the sense of GeoSPARQL.

Works are ongoing (esp. under the IFC Tunnel workgroup), aiming at expanding the compatibility with OGC standards in view of IFC 4.4. [1]

# External References
[1] [The IFC-Tunnel project – Extending the IFC standard to enable high-quality exchange of tunnel information models](https://mediatum.ub.tum.de/doc/1701568/vlftpzch4qp85zeexl28daurb.2022_Borrmann_IFC-Tunnel_ICCCBE.pdf): provides background information regarding alignment and its usage.